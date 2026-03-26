# Morning Briefings — Claude Code Template

A daily multi-source intelligence system powered by Claude Code. Scans your Twitter/X feed and Substack newsletters each morning, scores content against your interests, and delivers a unified briefing to your inbox.

## What It Does

1. **Scans Twitter/X** — Reads your feed, custom lists, and bookmarks via Claude in Chrome
2. **Scans Substacks** — Visits your newsletter subscriptions and extracts key content
3. **Writes a briefing** — Merges all sources, scores against your interest profile, produces a prioritized daily digest
4. **Emails it to you** — Sends the briefing to your inbox via Gmail

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI or Desktop)
- [Claude in Chrome](https://chromewebstore.google.com/detail/claude-in-chrome/) extension (for Twitter/web scanning)
- Gmail MCP integration (for email delivery)
- You must be logged into Twitter/X and Substack in Chrome
- You must be logged into Gmail

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/morning-briefings.git
cd morning-briefings
```

### 2. Find and replace placeholders

Search for these placeholders and replace them with your details:

| Placeholder | Replace with | Example |
|------------|-------------|---------|
| `{{YOUR_NAME}}` | Your name | `Jane Smith` |
| `{{YOUR_EMAIL}}` | Your Gmail address | `jane@gmail.com` |
| `{{YOUR_TWITTER_HANDLE}}` | Your Twitter/X handle | `@janesmith` |

Files that contain placeholders:
- `CLAUDE.md`
- `REFERENCES.md`
- `automation/CONTEXT.md`
- `skills/email-briefing/SKILL.md`
- `references/twitter_profile.md`
- `references/style-guide.md`

### 3. Fill in your interest profile

The most important setup step. Edit these files:

- **`REFERENCES.md`** — Your interest areas (with weights), Twitter accounts to monitor, and Substack subscriptions
- **`references/twitter_profile.md`** — Detailed breakdown of your interests and key accounts
- **`references/style-guide.md`** — Your writing voice (for the content/thread drafting features)

**Quick method:** Open Claude Code in this directory and say:

> "Scan my Twitter bookmarks at x.com/i/bookmarks and my following list, then fill in REFERENCES.md and twitter_profile.md based on what you find."

Claude will use Chrome to analyze your actual Twitter activity and build your profile automatically.

### 4. Set up MCP connections

Make sure you have these MCP integrations configured in Claude Code:

- **Claude in Chrome** — For browser automation (Twitter scanning, Substack reading)
- **Gmail** — For email delivery (sending briefings)

### 5. Run your first briefing

Open Claude Code in this directory and say:

> "Do the morning briefing"

Claude will run the full pipeline: Twitter scan → Substack scan → Write briefing → Email it to you.

## Usage

### Daily Commands

| Say this | What happens |
|---------|-------------|
| "Morning briefing" | Runs the full pipeline (Twitter + Substack + briefing + email) |
| "Scan Twitter" | Just scans your Twitter feed |
| "Scan Substacks" | Just scans your newsletter subscriptions |
| "Write the briefing" | Merges today's scans into a unified briefing |
| "Email the briefing" | Sends today's briefing to your inbox |

### Other Commands

| Say this | What happens |
|---------|-------------|
| "Draft a thread about [topic]" | Creates a Twitter thread draft from research |
| "Research [account/topic]" | Deep-dive on a specific account or topic |
| "What happened today?" | Reviews the latest briefing and sources |

## Project Structure

```
├── CLAUDE.md              ← Main routing file (Claude reads this first)
├── REFERENCES.md          ← Your interest profile and account lists
├── /research              ← Research workspace (scans, briefings, profiles)
├── /content               ← Content creation workspace (drafts, published)
├── /automation            ← Automation workspace (scripts, schedules, logs)
├── /skills                ← Plug-and-play skill definitions
│   ├── /twitter-scan      ← Scan Twitter feed
│   ├── /substack-scan     ← Scan Substack newsletters
│   ├── /briefing-writer   ← Write unified briefing
│   ├── /email-briefing    ← Send briefing via email
│   ├── /thread-drafter    ← Draft Twitter threads
│   ├── /memory-migration  ← Migrate Claude memory to Open Brain
│   ├── /second-brain-migration ← Migrate notes to Open Brain
│   └── /open-brain-spark  ← Generate Open Brain use cases
└── /references            ← Interest profile and style guide
```

## How It Works

The system is organized around three concepts:

1. **Workspaces** — Research, Content, and Automation rooms, each with their own `CONTEXT.md` that tells Claude how to work in that space
2. **Skills** — Modular `SKILL.md` files that define specific tasks (scan Twitter, write briefing, etc.)
3. **References** — Your interest profile that drives scoring and prioritization

Claude reads `CLAUDE.md` first to route your request to the right workspace and skills. The interest profile in `REFERENCES.md` determines what gets highlighted in your briefing.

## Customization

### Adding new interest areas
Edit the scoring weights table in `REFERENCES.md`. Weights should add up to 100%.

### Adding new sources
Create a new skill in `/skills/` following the pattern of existing skills. Add it to the routing table in `CLAUDE.md`.

### Changing briefing format
Edit `/skills/briefing-writer/SKILL.md` to adjust sections, formatting, or scoring rules.

### Adjusting scan depth
Edit `/skills/twitter-scan/SKILL.md` to change how many screenfuls to scan or which lists to check.

## License

MIT
