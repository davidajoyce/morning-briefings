# Skill: Briefing Writer

## What This Skill Does

Takes raw scan notes from all sources (Twitter, Substacks, web) and produces a unified daily briefing markdown scored against the user's interest profile.

## When to Use

- After completing source scans (twitter-scan, substack-scan)
- When the user asks for a summary of what's happening
- As step 3 of the full morning routine pipeline

## Input

- Raw notes from `/research/sources/twitter/scan_YYYY-MM-DD.md`
- Raw notes from `/research/sources/substacks/scan_YYYY-MM-DD.md`
- Raw notes from `/research/sources/web/scan_YYYY-MM-DD.md` (if exists)
- Interest profile from REFERENCES.md (including Substack tiers)

## Output Format

```markdown
# Morning Briefing — [DATE]

**Sources scanned:** Twitter ([X] posts), Substacks ([Y] newsletters), Web ([Z] articles)
**Top signal today:** [one sentence — the single most important thing]

---

## Must-Read (Top 5-8 — click these first)

### 1. [Title/Topic]
**Source:** [Twitter — @handle | Substack — Newsletter Name | Web — Site Name]
**Link:** [direct URL to tweet/post/article]
**Why this matters:** [2-3 sentences connecting to the user's specific interests]

> [Actual tweet text or key excerpt from the post — enough to skim without clicking]

- Relevance: [which interest areas it hits]
- Engagement: [likes, RTs for tweets | N/A for Substacks]

[repeat for each must-read]

---

## [Interest Area 1]
- **[Item]** ([Source]) — [summary] — [link]

## [Interest Area 2]
- **[Item]** ([Source]) — [summary] — [link]

## From Your Substacks
- **[Newsletter Name]:** "[Post Title]" — [1-2 sentence summary] — [link]
  - PAID if from a paid subscription

## Quick Hits
- [other notable items with links]

---

## Cross-Source Connections
[Flag any items where a Substack post expands on a Twitter thread, or multiple sources cover the same topic]

## Accounts / Newsletters You Might Want to Follow
[only if new high-signal sources were discovered]
```

## Scoring Criteria

Score each captured item against the interest profile weights defined in REFERENCES.md. Items matching higher-weighted interest areas get priority placement.

## Source-Specific Rules

### Twitter Items
- Include the full tweet text as a blockquote
- Link format: `https://x.com/[handle]/status/[tweet_id]`
- Include engagement numbers (likes, RTs, views)
- Note if the poster is someone the user follows vs algorithmic

### Substack Items
- Include the post title and 2-3 key takeaways
- Link to the full Substack post URL
- Flag paid content — the user pays for these so they get priority
- Note which tier the newsletter is in (from REFERENCES.md)

### Web Items
- Include the article title and source
- Link to the original URL
- Brief summary of why it's relevant

## Rules

- Must-Read section: only items the user should actually click on. Quality over quantity.
- Every item must have a direct, clickable link
- Every item must have enough content to skim without clicking
- If it's a slow news day, say so. Don't pad.
- Cross-source connections are gold — always flag when multiple sources cover the same topic
- Paid Substack content gets a boost — the user is paying for it
- Always note the source type (Twitter/Substack/Web) on each item
- End with suggested new follows only if genuinely high-signal new voices appeared

## Save To

`/research/briefings/briefing_YYYY-MM-DD.md`
