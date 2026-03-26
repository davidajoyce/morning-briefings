# Research Room

## What This Workspace Is For

Daily multi-source intelligence gathering. This is where you scan the user's Twitter feed, Substack newsletters, and web sources to find what matters. Everything starts here — the morning briefing, topic deep-dives, and account profiling all happen in this room.

## Sources

1. **Twitter/X** — Home feed, custom lists, bookmarks, key accounts (via Claude in Chrome)
2. **Substacks** — Newsletter emails in Gmail (via Gmail MCP tools)
3. **Web/RSS/Blogs** — Manual additions or future RSS integration

## The Process

1. **Twitter Scan** — Open Chrome, go to x.com/home, scroll the "For you" feed and any custom lists. Capture posts that match the interest profile in REFERENCES.md. Save to `/sources/twitter/scan_YYYY-MM-DD.md`.
2. **Substack Scan** — Search Gmail for recent Substack deliveries. Read and extract key content from priority newsletters. Save to `/sources/substacks/scan_YYYY-MM-DD.md`.
3. **Bookmark Check** — Visit x.com/i/bookmarks periodically to see what the user has saved recently. New bookmarks are strong signals of shifting interests.
4. **Account Check** — For high-priority accounts (listed in REFERENCES.md), check their recent posts if they haven't shown up in the feed.
5. **Score & Rank** — Match every captured item (tweets, newsletter posts, articles) against the interest profile. Assign relevance based on topic match, engagement levels, and source tier.
6. **Write Briefing** — Produce a unified daily briefing in /briefings using the briefing-writer skill format. Merge all sources into one document.
7. **Flag New Patterns** — If you notice a new topic, account, or newsletter showing up repeatedly, note it in /raw-notes for potential addition to the interest profile.

## What Good Output Looks Like

- A unified daily briefing with 5-10 must-read items from across all sources
- Each item includes a direct link (tweet URL, Substack post URL) so the user can click through
- Actual content excerpts / tweet text included so the user can skim without clicking
- Sections organized by interest area (matching the categories in REFERENCES.md)
- Source labeled on each item (Twitter, Substack, Web) so the user knows where it came from
- Paid Substack content flagged — the user is paying for it, so it should get extra attention
- Cross-source connections highlighted (e.g., "This Substack post expands on the Twitter thread from @handle")
- Suggested accounts/newsletters to follow if new high-signal voices appear
- Honest — skip low-quality content even if it's from followed accounts or paid newsletters

## What to Avoid

- Don't include ads or promoted content unless genuinely relevant
- Don't pad the briefing with filler — if it's a slow day, say so
- Don't over-summarize — the user wants to know what to click on, not a replacement for reading
- Don't ignore the sidebar trending topics on Twitter — they often contain relevant signals
- Don't treat all Substacks equally — prioritize Tier 1 newsletters over Tier 3

## Files in This Workspace

- `/briefings` — Unified daily briefings, named `briefing_YYYY-MM-DD.md`
- `/sources/twitter` — Raw Twitter scan notes, named `scan_YYYY-MM-DD.md`
- `/sources/substacks` — Raw Substack scan notes, named `scan_YYYY-MM-DD.md`
- `/sources/web` — Raw web/blog scan notes, named `scan_YYYY-MM-DD.md`
- `/profiles` — Deep profiles of specific accounts or topics
- `/raw-notes` — Unprocessed captures, screenshots, thread saves
