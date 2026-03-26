# Skill: Substack Scan

## What This Skill Does

Scans the user's Substack subscriptions via Claude in Chrome, visiting each newsletter's homepage to capture recent posts for the daily briefing. The user should be logged into Substack so paid content is accessible.

## When to Use

- Morning briefing scan (after Twitter scan)
- When the user asks what's new on Substacks
- Periodic catch-up on newsletters

## Process

### Step 1: Open Substack Homepage

- Use Claude in Chrome tools
- Navigate to https://substack.com/home (personalized feed)
- Wait for feed to load (3 seconds)
- Screenshot and scan the feed for recent posts from subscribed newsletters
- This gives a quick overview of what's been published in the last 24-48 hours

### Step 2: Visit Tier 1 Newsletters Directly

Check each Tier 1 newsletter's homepage for recent posts (last 1-3 days). Refer to REFERENCES.md for the full list and URLs.

For each newsletter:
1. Navigate to the homepage
2. Screenshot to see the latest posts and dates
3. Click into posts from the last 1-3 days
4. Use `get_page_text` to extract the full article content
5. Capture key details (see Step 4)

### Step 3: Scan Tier 2 Headlines

For Tier 2 newsletters, visit their homepages and capture headlines + subtitles only. Click in if the headline matches the interest profile.

### Step 4: Extract Content from Each Post

For each relevant post, capture via Chrome:
- Post title
- Author / newsletter name
- Publication date
- Full article content or key sections (use `get_page_text`)
- The direct URL to the post (copy from browser address bar)
- Any links, tools, or repos mentioned in the post

### Step 5: Score Against Interest Profile

Score each post against the interest profile in REFERENCES.md using the weights defined there.

### Step 6: Capture Output

For each relevant post, record:
- Newsletter name and author
- Post title
- Key takeaways (2-3 bullet points)
- Actual excerpt from the post (enough to skim without clicking)
- Direct link to the Substack post URL
- Interest profile match and score
- Whether it's from a paid subscription (flag these — the user is paying for them)

## Output

A raw notes file saved to `/research/sources/substacks/scan_YYYY-MM-DD.md` containing all captured posts, ready for the briefing-writer skill to merge.

## Output Format

```markdown
# Substack Scan — [DATE]

**Newsletters checked:** [X]
**Relevant posts:** [Y]

---

## Post: [Title]
**Newsletter:** [Name] by [Author]
**Tier:** [1/2/3]
**Paid:** [Yes/No]
**Date:** [publication date]
**Link:** [direct URL to the post]
**Interest match:** [Area] ([score]%)

**Key excerpt:**
> [1-2 paragraph excerpt from the post — enough to skim]

**Key points:**
- [point 1]
- [point 2]
- [point 3]

---

[repeat for each post]
```

## Tips

- Paid newsletters should get extra weight — the user is paying for this content and Chrome gives full access since they're logged in
- If a Substack post directly relates to something found in the Twitter scan, flag the connection
- Some newsletters are daily, some are weekly — adjust expectations accordingly
- For very long articles (podcast transcripts, deep dives), capture the intro + key sections rather than trying to get everything
- If `get_page_text` returns too much content, use screenshots + scrolling to capture the key parts visually
- Substack URLs follow the pattern: `https://[newsletter].substack.com/p/[post-slug]` — always capture the full URL for the briefing
- Some newsletters use custom domains — the URLs in REFERENCES.md account for this
