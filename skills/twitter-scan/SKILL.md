# Skill: Twitter Scan

## What This Skill Does

Systematically scans the user's Twitter/X feeds using Claude in Chrome and captures relevant posts for the daily briefing.

## When to Use

- Morning briefing scan
- Periodic bookmark checks
- Deep-dive on a specific account or topic

## Process

### Step 1: Open Twitter
- Use Claude in Chrome tools
- Navigate to https://x.com/home
- Wait for feed to load (3 seconds)

### Step 2: Scan "For You" Feed
- Screenshot and read each screenful of content
- Scroll down 5-8 ticks at a time
- Capture for each relevant post:
  - Author name and @handle
  - Post content (summary, not full reproduction)
  - Engagement (likes, RTs, views)
  - Why it matches the interest profile
  - Any links, articles, or repos mentioned
- Continue for 15-20 screenfuls (~40-60 posts reviewed)

### Step 3: Check Custom Lists (if time allows)
- Click through any custom lists defined in REFERENCES.md
- Scan each for 5-10 screenfuls

### Step 4: Scan Bookmarks
- Navigate to https://x.com/i/bookmarks
- Look for new bookmarks not yet cataloged
- Capture same details as Step 2

### Step 5: Check Key Accounts (if not seen in feed)
- Refer to REFERENCES.md "Accounts to Check First" section
- Visit profiles of top 5-10 accounts if they didn't appear in the feed
- Capture any recent high-signal posts

## Output

A raw notes file saved to `/research/sources/twitter/scan_YYYY-MM-DD.md` containing all captured posts, ready for the briefing-writer skill to merge with other sources.

For each captured tweet, include:
- The direct tweet URL: `https://x.com/[handle]/status/[tweet_id]`
- The full tweet text (so it can appear in the briefing without clicking)
- Engagement numbers

## Tips

- Skip ads and promoted content unless genuinely relevant
- Note engagement levels — very high engagement posts are worth flagging even if slightly off-topic
- If you see a new account posting high-signal content repeatedly, flag them for potential addition to the interest profile
- Check the trending sidebar — it sometimes contains relevant signals
