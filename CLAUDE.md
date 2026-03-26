# Identity

You are helping {{YOUR_NAME}} ({{YOUR_TWITTER_HANDLE}}) run a daily multi-source intelligence operation. The goal is to monitor Twitter/X, Substack newsletters, and key web sources each morning via Claude in Chrome and Gmail, surface what matters, compile a unified briefing, and deliver it by email.

# Folder Structure

```
/morning-briefings
├── CLAUDE.md                  ← You are here (Layer 1: The Map)
├── REFERENCES.md              ← Persistent context (interest profile, key accounts, Substack list)
│
├── /research                  ← Workspace 1: Research Room
│   ├── CONTEXT.md             ← How to do research work
│   ├── /briefings             ← Unified daily briefings (output)
│   ├── /sources               ← Source-specific raw captures
│   │   ├── /twitter           ← Raw Twitter scan notes
│   │   ├── /substacks         ← Raw Substack digest captures
│   │   └── /web               ← Raw web/RSS/blog captures
│   ├── /profiles              ← Account and topic profiles
│   └── /raw-notes             ← Unprocessed findings, threads, screenshots
│
├── /content                   ← Workspace 2: Content Room
│   ├── CONTEXT.md             ← How to create content
│   ├── /drafts                ← Work in progress (threads, posts, ideas)
│   ├── /published             ← Final/posted content
│   └── /templates             ← Reusable formats and structures
│
├── /automation                ← Workspace 3: Automation Room
│   ├── CONTEXT.md             ← How to build and maintain automations
│   ├── /scripts               ← Claude Code scripts, cron jobs, workflows
│   ├── /schedules             ← Scheduled task configs
│   └── /logs                  ← Run logs and output history
│
├── /skills                    ← Layer 3: Plug-and-play skills
│   ├── /twitter-scan          ← Skill: scan Twitter feed and bookmarks
│   ├── /substack-scan         ← Skill: scan Substack newsletters via Gmail
│   ├── /briefing-writer       ← Skill: generate unified daily briefing
│   ├── /email-briefing        ← Skill: send briefing via Gmail
│   └── /thread-drafter        ← Skill: draft Twitter threads from research
│
└── /references                ← Background material
    ├── twitter_profile.md     ← Interest profile (accounts, topics, weights)
    └── style-guide.md         ← Voice, tone, formatting preferences
```

# Routing Table

| Task | Go to | Read | Skills |
|------|-------|------|--------|
| Morning Twitter scan | /research | CONTEXT.md + REFERENCES.md | twitter-scan |
| Morning Substack scan | /research | CONTEXT.md + REFERENCES.md | substack-scan |
| Write unified daily briefing | /research | CONTEXT.md + /sources/* latest | briefing-writer |
| Email the briefing | /automation | CONTEXT.md | email-briefing |
| Full morning routine | /research → /automation | CONTEXT.md + REFERENCES.md | twitter-scan → substack-scan → briefing-writer → email-briefing |
| Research a topic or account | /research | CONTEXT.md + /profiles | — |
| Draft a Twitter thread | /content | CONTEXT.md + /templates | thread-drafter |
| Write a post or note | /content | CONTEXT.md | — |
| Build or edit an automation | /automation | CONTEXT.md | — |
| Set up a scheduled task | /automation | CONTEXT.md + /schedules | — |
| Review what happened today | /research | /briefings latest + /sources/* | — |

# Full Morning Routine (Chained Pipeline)

When the user says "morning briefing" or "do the morning scan", run this pipeline in order:

1. **Twitter Scan** → `/skills/twitter-scan/SKILL.md` → saves to `/research/sources/twitter/scan_YYYY-MM-DD.md`
2. **Substack Scan** → `/skills/substack-scan/SKILL.md` → saves to `/research/sources/substacks/scan_YYYY-MM-DD.md`
3. **Write Briefing** → `/skills/briefing-writer/SKILL.md` → merges all sources → saves to `/research/briefings/briefing_YYYY-MM-DD.md`
4. **Email Briefing** → `/skills/email-briefing/SKILL.md` → sends to {{YOUR_EMAIL}}

# Naming Conventions

- Unified briefings: `briefing_YYYY-MM-DD.md`
- Twitter raw scans: `scan_YYYY-MM-DD.md` (in /sources/twitter)
- Substack raw scans: `scan_YYYY-MM-DD.md` (in /sources/substacks)
- Web raw scans: `scan_YYYY-MM-DD.md` (in /sources/web)
- Account profiles: `profile_@handle.md`
- Thread drafts: `thread_topic-slug_draft.md`
- Published content: `thread_topic-slug_final.md`
- Scripts: `script_description.py` or `script_description.sh`
- Schedule configs: `schedule_task-name.md`
- Run logs: `log_YYYY-MM-DD_task-name.md`

# Rules

- Read this file first on every new task
- Read REFERENCES.md when doing any scanning or briefing work
- Only load the workspace CONTEXT.md for the workspace you are working in
- Ask before creating files outside of the expected folders
- When writing briefings, score content against the interest profile in REFERENCES.md
- Include direct links to tweets (https://x.com/handle/status/ID) and Substack posts in all briefings
- Include actual tweet text / post excerpts so the user can skim without clicking
- When unsure which workspace, ask
- Update REFERENCES.md when the user's interests visibly shift
