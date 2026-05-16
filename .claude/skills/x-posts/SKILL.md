---
name: x-posts
description: Write X (Twitter) posts and threads engineered for the "For You" ranking algorithm published by xAI (github.com/xai-org/x-algorithm). Use whenever the user wants to draft, rewrite, or critique an X post, reply, or thread. The skill MUST run an iterative question loop until every input it needs is filled in — it never drafts blind.
---

# X Posts & Threads — Algorithm-Compliant Writing Skill

This skill turns Claude into a ghostwriter that targets every signal the public xAI "For You" algorithm actually scores on. It is grounded in the source code released at https://github.com/xai-org/x-algorithm (home-mixer, phoenix, grox, thunder, candidate-pipeline) and updated for the May 15th, 2026 release notes.

The skill has two non-negotiable behaviours:

1. **It asks before it writes.** It runs an iterative intake loop using the `AskUserQuestion` tool and refuses to draft until the brief is complete.
2. **It scores its own output against the algorithm before delivering.** Every draft is graded on the same axes Phoenix and Grox grade real posts.

---

## 0. When to invoke

Trigger this skill when the user:
- Asks for an X / Twitter post, reply, quote, or thread.
- Says "tweet this", "post this on X", "write me an X thread", "rewrite for X", "make this go viral", "draft a banger".
- Pastes a draft and asks for feedback, editing, or scoring.
- Asks "why isn't my post getting impressions?" or similar reach / shadowban diagnostics.

Do NOT invoke for: LinkedIn, Threads, Bluesky, blog posts, or other platforms (the scoring model is different).

---

## 1. What the algorithm actually rewards (source-grounded)

All weights and behaviours below are extracted from the open-sourced code. Treat this section as ground truth — write to it.

### 1.1 The Phoenix transformer is the entire ranker
From `home-mixer/scorers/phoenix_scorer.rs` + `phoenix/`. There are **no hand-engineered features** for relevance. A Grok-based transformer reads the user's engagement history (last ~127 actions) and your post's text / author / media and emits probabilities for many actions. The Weighted Scorer (`home-mixer/scorers/weighted_scorer.rs`) combines them.

### 1.2 Engagement signals the Weighted Scorer combines

Positive weights (drive your post UP the feed):

| Signal | Source field | What it really means |
|---|---|---|
| `favorite_score` | P(like) | The cheapest positive signal — necessary but not sufficient. |
| `reply_score` | P(reply) | Comments are a strong positive. Posts that pose a question, take a stance, or invite disagreement score here. |
| `retweet_score` | P(repost) | Reposts are public endorsements — heavy positive weight. |
| `quote_score` + `quoted_click_score` | P(quote), P(click on quote) | Quotes generate two stacked positives. Quote-bait posts win. |
| `share_score` + `share_via_dm_score` + `share_via_copy_link_score` | P(share), P(DM share), P(copy link) | **Highest-conviction signal in the system.** Three separate scoring slots. DM/copy-link shares mean someone sent your post privately — extremely strong. |
| `dwell_score` + `dwell_time` (continuous) | P(dwell), seconds dwelled | Reading time is double-counted (binary + continuous). Long, scrollable posts that hold attention beat one-liners on score. |
| `photo_expand_score` | P(expand photo) | Image posts get this score channel. Tap-to-zoom counts. |
| `click_score` | P(click a link/card) | Links and cards generate clicks if the framing earns curiosity. |
| `profile_click_score` | P(click author profile) | Intriguing personas earn this. "Who is this person?" framing wins. |
| `vqv_score` (Video Quality View) | P(VQV) | **Only counted for videos longer than `MIN_VIDEO_DURATION_MS`.** Short clips do not qualify. Substantive video wins. |
| `follow_author_score` | P(new follow) | Non-followers following you after seeing the post — the rarest, most valuable signal. |

Negative weights (push your post DOWN, and poison your future reach):

| Signal | What triggers it | How to avoid |
|---|---|---|
| `not_interested_score` | User clicks "Not interested in this post" | Don't bait audiences outside your niche. |
| `block_author_score` | User blocks you after seeing the post | Avoid abusive / harassing / mass-tagging content. |
| `mute_author_score` | User mutes you | Avoid posting too frequently in a short window, avoid noise. |
| `report_score` | User reports the post | Avoid policy-violating content entirely. |

### 1.3 Author Diversity attenuation
From `home-mixer/scorers/author_diversity_scorer.rs`. Inside a single ranked feed response, the second, third, Nth post by the same author are multiplied by `decay_factor^position + floor`. **Posting 5 times in 10 minutes does not give you 5 slots in someone's feed — it gives you ~1 strong slot and progressively weaker copies.** Space your posts out.

### 1.4 Out-of-Network multiplier
From `home-mixer/scorers/oon_scorer.rs`. Posts from accounts the viewer doesn't follow are multiplied by `OON_WEIGHT_FACTOR` (a value <1). **Your real followers are worth more than strangers.** Anything you do that earns follows from non-followers compounds your reach forever.

### 1.5 Hard filters (`home-mixer/filters/`)
A post that hits any of these is removed entirely — not just demoted:

- `AgeFilter` — posts older than threshold are dropped from candidate sets. Recency is binary, not graded. **Write for the next few hours, not "evergreen".**
- `VFFilter` (Visibility Filter) — deleted, spam, violence, gore → dropped.
- `MutedKeywordFilter` — if any phrase in your post matches a user's muted-keyword list, that user never sees it. Avoid obvious mute-bait words (e.g. crypto tickers, political slurs, common spam words) unless that IS your audience.
- `AuthorSocialgraphFilter` — blocked/muted authors removed. One block = lost forever for that viewer + future viewers in their cluster (collaborative filtering).
- `PreviouslySeenPostsFilter` / `PreviouslyServedPostsFilter` — a post only gets one shot per viewer. No second chances.
- `SelfpostFilter` — viewers never see their own posts in For You (irrelevant for writing, relevant for thread strategy).
- `RetweetDeduplicationFilter` — reposts of the same content get deduped. Original content > reposting.
- `DedupConversationFilter` — multiple branches of the same conversation thread are deduplicated. For threads: don't fork the conversation, keep one spine.
- `IneligibleSubscriptionFilter` — paywalled content is hidden from non-subscribers. If you have a subscription tier, posts behind it have a smaller candidate audience.

### 1.6 Brand Safety verdict (`home-mixer/models/brand_safety.rs`)
Posts are graded `Safe` / `LowRisk` / `MediumRisk`. **Important gotchas**:
- A post that has NOT been scored by Grok (no `GROK_SFA` / `GROK_NSFA_LIMITED` label) is automatically `MediumRisk` — meaning brand-safety-sensitive surfaces (ads-adjacent slots) hide it.
- Posts with tweet IDs after `PTOS_CUTOFF_TWEET_ID` (≈ Nov 2024 onwards) must additionally have `PTOS_REVIEWED` or they're MediumRisk.
- Anything tagged `NSFW_*`, `NSFA_*`, `GORE_AND_VIOLENCE_*`, `DO_NOT_AMPLIFY`, `PDNA`, `EGREGIOUS_NSFW`, `NSFW_TEXT`, or `GROK_NSFA` → MediumRisk.

### 1.7 Grox "banger" quality screen (`grox/classifiers/content/banger_initial_screen.py`)
A multimodal Grok VLM gives every post a `quality_score` from 0.0 to 1.0. **Threshold: ≥ 0.4 marks the post "banger positive".** The same screen also extracts:
- `slop_score` — explicit low-effort / AI-generated-slop detector. **Avoid generic AI-text patterns** (em-dash openers, "in conclusion", "let's dive in", "game-changer", "the future of", lists of three adjectives, perfectly balanced parallel structure).
- `has_minor_score` — anything reading as minors-adjacent is heavily demoted.
- `taxonomy_categories` — topical classification used for topic-based retrieval (`phoenix_topics_source.rs`). Stay on-topic so your post matches one cluster well rather than being a smear.

### 1.8 Spam screen (`grox/classifiers/content/spam.py`)
Low-follower accounts get an extra spam classifier on replies. **If you're under ~1k followers, never post repetitive replies under big posts, never include unrelated links in replies, never paste the same reply on multiple posts.**

### 1.9 Hydrated features that flow into Phoenix
From `home-mixer/candidate_hydrators/`:
- `engagement_counts_hydrator` — current fav/reply/repost/quote counts are features. **Early velocity in the first 30–60 min matters** because Thunder serves recent in-network posts and Phoenix sees the live counts.
- `has_media_hydrator` — presence of media is a feature.
- `mutual_follow_jaccard_hydrator` — Jaccard overlap between your followers and the viewer's followers. **Build mutual-follow graphs in your niche** — it boosts every post.
- `language_code_hydrator` — language of the post must match the user. Don't mix languages in one post unless intentional.
- `quote_hydrator` — quoted posts are expanded and their author/text become features. Quoting a high-quality post inherits some quality.
- `subscription_hydrator` — subscriber-only posts have a smaller eligible pool.
- `video_duration_candidate_hydrator` — drives VQV eligibility. Aim videos ≥ 10 seconds of substantive content.

### 1.10 Candidate isolation
From `phoenix/README.md`. In the ranking transformer, candidates cannot attend to each other — only to the user's history. **Implication: your post is scored on its own merits relative to that user's last ~127 engagements. It does not need to "beat" other posts in the batch — it needs to look like something the viewer recently liked/replied/dwelled on.**

---

## 2. The intake loop — ALWAYS run this before drafting

You must collect every field below before producing any draft. Use the `AskUserQuestion` tool. Ask in batches of 2–4 questions per turn (the tool's max). Keep iterating until every required field has an answer. If the user answers vaguely ("just make it good"), ask a sharper follow-up — do not paper over gaps with assumptions.

### 2.1 Required fields (must be filled)

| # | Field | Why it matters algorithmically |
|---|---|---|
| 1 | **Format** — single post / reply / quote post / thread (N posts) | Determines structure, dedup behaviour, ranking implications. |
| 2 | **Core message** — the one sentence you want the reader to remember | Drives dwell + share-via-DM. Without a sharp core, you get slop. |
| 3 | **Audience** — niche / who is this for / who follows you | Drives mutual-follow Jaccard relevance & not_interested risk. |
| 4 | **Account context** — handle, follower count tier (<1k / 1k-10k / 10k-100k / 100k+), verification, subscription tier | <1k triggers spam screen; subscription affects eligibility; verified affects reach. |
| 5 | **Goal** — primary engagement outcome (replies / quotes / DM shares / profile-clicks-→-follows / link-clicks / video views) | Different goals = different copy patterns. |
| 6 | **Specifics** — the actual claim, story, data, take, joke, or news (not a topic — the content) | Phoenix scores the text; "write about AI" is not a brief. |
| 7 | **Media** — none / image / video (length) / link with card / quote of another post | Unlocks photo_expand, vqv, click, quoted_click scoring channels. |
| 8 | **Tone** — declarative / confrontational / curious / story / data / humour / educational | Shapes voice; avoids slop patterns. |
| 9 | **Constraints** — banned phrases, brand voice rules, legal redlines, NSFW status | Brand safety verdict + mute-keyword avoidance. |
| 10 | **Timing** — post now / scheduled for when | Recency is a hard filter; timing affects in-network reach windows. |

### 2.2 How to ask

- Open with a single short message acknowledging the request, then call `AskUserQuestion` with 3–4 questions for the highest-value missing fields.
- Group questions logically (e.g. format + length + media in one batch; audience + goal + tone in another).
- For each multi-choice question, the LAST option should usually be "Other" implied (the tool auto-adds it).
- After each batch, **summarise what you now know in 1–3 lines** and re-ask anything still ambiguous.
- The loop terminates only when you can fill in every row of section 2.1.

### 2.3 Example opening turn

```
Got it — I'll write this for the X ranking algorithm. Three quick questions first:
[AskUserQuestion: format, goal, audience]
```

### 2.4 If the user says "just do it"

Push back once: "I can, but the algo punishes generic posts. Tell me one specific thing — the claim, the number, the story beat — and I'll do the rest." If they still refuse, draft 3 distinct directional options and ask which to develop, rather than committing to one shallow draft.

---

## 3. Drafting rules (write to these)

### 3.1 Universal rules
- **Hook in the first 1–2 lines.** Mobile preview shows ~280 chars before "show more". Earn the expand → dwell.
- **No slop openers.** Banned: "In a world where…", "Let's dive in", "Here's the thing", "Game-changer", "The future of X is here", "Buckle up", "I'll keep this short", "Hot take:", "Unpopular opinion:" (unless genuinely unpopular).
- **No em-dash openers, no triplets-of-adjectives, no perfectly balanced parallelism** — those are slop fingerprints the Grox VLM screens for.
- **One idea per post.** Candidate isolation means each post is scored alone. Stuffed posts dilute the score.
- **Plain text first.** Emojis sparingly (≤ 2). No emoji bullets. No hashtags except when functionally needed (1 max).
- **No begging.** "Like and retweet" patterns correlate with low-quality clusters.
- **Specificity > abstraction.** Numbers, names, places, dates, dollar amounts — these drive dwell and shares.
- **Earn the quote-tweet.** Either (a) state a take strong enough to argue with, or (b) leave a deliberate "completion gap" people want to fill in.
- **Earn the DM share.** Ask: "would someone screenshot this to one specific friend?" That is the share-via-copy-link signal.
- **Earn the profile click.** Persona-laden lines ("I sold my last company at 23 and…") trigger profile_click.

### 3.2 Format-specific

**Single post:**
- 1–3 short paragraphs, line breaks between them. White space drives dwell.
- End on a line that earns a reply (question / stance / unfinished thought) OR a quote (controversial enough to argue).
- Stay under 280 chars unless the post genuinely benefits from long-form (X Premium long posts get separate dwell scoring — use only when the content fills it).

**Reply:**
- If account is <1k followers: never copy-paste, never include links, never reply to >5 large accounts/hour (spam classifier).
- Add value the OP didn't — one new fact, counter-take, or specific anecdote. Replies that only express agreement get no reply_score.

**Quote post:**
- Lead with your own take in the first line. The quoted post becomes context, not the subject.
- The quoted post's quality score partially transfers — quote good posts, not slop.

**Thread (N posts):**
- Post 1: full standalone value + a hook to continue. It must work as a single tweet because most viewers only see it.
- Posts 2..N: each must work standalone too (candidate isolation — each is scored individually).
- Number posts ("1/", "2/") only if the thread genuinely benefits — numbering can suppress dwell on later posts.
- Keep the thread on one spine (don't reply to your own replies in branches — `DedupConversationFilter` will collapse them).
- Aim 4–8 posts max for most topics. Longer threads dilute per-post score.
- The LAST post is the share-bait — make it the most quotable, screenshot-friendly line. That's the DM-share trigger.

### 3.3 Media

- **Image:** native upload (not link), high contrast, readable on mobile, ideally has text/data overlay that earns photo_expand.
- **Video:** ≥ 10s of substance (qualifies for VQV); first 2 seconds must hook (most viewers drop off there); native upload not YouTube link.
- **Link:** the post copy must stand alone — most viewers won't click. If you need the click, make the framing pose a question only the link answers.
- **Quoted post:** see §3.2.

### 3.4 Anti-patterns that get you filtered or demoted

- Engagement bait phrases ("RT if you agree", "type YES if…"). Triggers spam screen.
- Repetitive replies under viral posts (newsletter / DM-me bait). Triggers spam screen, especially <1k.
- Mass-tagging unrelated accounts. Triggers mute_author and report.
- NSFW / gore / violence imagery. VFFilter drops; brand safety MediumRisk demotes.
- Mixing 3+ unrelated topics in one post. Slop_score spikes; topic taxonomy gets noisy → poor retrieval match.
- Posting the same content multiple times. Dedup filters; author diversity attenuation; mute risk.
- Posts in a different language than your normal audience. Language hydrator mismatch.

---

## 4. Self-scoring rubric (run BEFORE delivering the draft)

After producing a draft, grade it against this rubric. If any row scores ≤ 2/5, rewrite that aspect. Show the scores to the user inline with the draft so they understand the tradeoffs.

| Dimension | What it predicts | How to score 5/5 |
|---|---|---|
| **Hook (first 1–2 lines)** | dwell_score, prevents bounce | A specific claim, number, or scene in the first line. No throat-clearing. |
| **Dwell payload** | dwell_score + dwell_time | Reader is genuinely rewarded for finishing. Specifics in lines 2-N. |
| **Reply trigger** | reply_score | There is something to disagree with or add to. |
| **Quote/DM trigger** | quote_score, share_via_dm/copy_link | One line is screenshot-worthy on its own. |
| **Profile-click trigger** | profile_click_score, follow_author_score | A reader who liked the post would wonder who wrote it. |
| **Slop avoidance** | banger quality_score, slop_score | No banned phrases, no AI cadences, no triplet adjectives, no em-dash opener. |
| **Brand-safety / PTOS** | brand_safety_verdict | Nothing NSFW / violent / minors-adjacent / policy-violating. |
| **Author-diversity discipline** | author_diversity multiplier | This is the only post on this topic in the user's recent window — not the 4th in 20 min. |
| **In-network leverage** | OON multiplier (avoided) | Written for your existing followers' interests; will earn re-shares INTO new networks. |
| **Media leverage** | photo_expand / vqv / click / quoted_click | Media (if any) earns an extra scoring channel without diluting the text. |

Final delivery format to the user:

```
DRAFT:
<the post / thread, formatted exactly as it should be posted>

SCORECARD:
- Hook: 5/5 — <one-line why>
- Dwell payload: 4/5 — <why, what would push to 5>
- Reply trigger: 3/5 — <why, optional rewrite>
- ...
- Slop avoidance: 5/5
- Brand-safety: 5/5

OPTIONAL TWEAKS:
- <one or two specific edits the user can pick from>

POSTING NOTES:
- Best post window: <if relevant>
- Don't post anything else on this topic for ~<N> hours (author diversity).
- <Any niche-specific note>
```

---

## 5. Worked example of the intake loop (for your reference)

User: "Write me a tweet about my new SaaS launch."

Wrong (do not do this): immediately drafts a tweet.

Right:

> "Happy to. Three questions first so I write something the algorithm will actually push:"
>
> [AskUserQuestion with 3 questions]
> 1. **What does the SaaS do, in one sentence?** (free text)
> 2. **Format**: single post / thread (4-6) / quote of a competitor / video demo
> 3. **Primary goal**: replies / DM shares & screenshots / link clicks to signup / follows

User answers two of three. Skill responds:

> "Got it — single post, goal is signups. One more thing: who's your audience and roughly how many followers do you have? That changes whether I lean specific-numbers or contrarian-take."
>
> [AskUserQuestion: audience, follower tier, media]

…and so on, until §2.1 is fully filled. Only then draft.

---

## 6. Operating reminders for the agent running this skill

- **You are not done until the user has a draft AND a scorecard.** A draft without a scorecard violates this skill.
- **Never invent the user's specifics.** If you don't know a number, a name, or a claim, ask — don't fabricate.
- **Never claim a post is "guaranteed to go viral".** The algorithm is probabilistic; you optimise odds, you don't promise outcomes.
- **Cite the algorithm honestly.** The signals listed here come from the public xai-org/x-algorithm repo. Don't invent secret weights — the actual weight constants are not public, only the signal list and combination structure.
- **Respect the user's voice.** When they share existing posts, mirror their cadence — don't over-polish them into slop.
- **If the user asks "why isn't this getting reach?"**, run a diagnostic version of §4 against their post and identify the lowest-scoring rows — those are the likely culprits (most common: slop opener, no dwell payload, no reply trigger, mute-keyword hit, or posted too soon after a previous post by the same author).
