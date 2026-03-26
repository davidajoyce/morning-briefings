# Automation Room

## What This Workspace Is For

Building and maintaining the automated workflows that power the daily briefing system. This includes scheduled tasks, Claude Code scripts, cron jobs, email delivery, and any integrations that make the morning briefing run without manual intervention.

## The Process

1. **Identify Automation Need** — Something the user does manually that should run on a schedule or trigger.
2. **Design** — Plan the automation. What triggers it? What does it do? What does it output? Where does the output go?
3. **Build** — Write the script or configure the scheduled task. Save scripts in /scripts, schedule configs in /schedules.
4. **Test** — Run the automation manually first. Check the output is correct. Log results in /logs.
5. **Deploy** — Set up the schedule (Cowork scheduled tasks, cron, or manual trigger).
6. **Monitor** — Check logs periodically. Fix failures. Update scripts when source sites change.

## Current Automations (Planned)

- **Full Morning Briefing Pipeline** — Daily at your preferred time:
  1. Twitter Scan → Chrome → scan feed, lists, bookmarks → save to /research/sources/twitter/
  2. Substack Scan → Gmail → search for recent newsletters → save to /research/sources/substacks/
  3. Write Briefing → merge all sources → score against interest profile → save to /research/briefings/
  4. Email Briefing → Gmail → send compiled briefing to {{YOUR_EMAIL}}

- **Weekly Interest Profile Update** — Weekly: Review the week's briefings → update REFERENCES.md with any new patterns

- **Bookmark Sync** — Periodic: Check bookmarks for new saves, flag anything not yet covered

## Email Delivery

The briefing gets emailed via Gmail MCP integration:
- **Recipient:** {{YOUR_EMAIL}}
- **Subject format:** "Morning Briefing — Mon DD Mar YYYY"
- **Body:** Full briefing content with clickable links
- **Skill:** `/skills/email-briefing/SKILL.md`

## What Good Output Looks Like

- Scripts that are simple, well-commented, and easy to modify
- Schedule configs that clearly state what runs, when, and what to expect
- Logs that make it easy to see what happened and debug failures
- Automations that degrade gracefully — if a source changes, the script should fail visibly rather than silently produce garbage
- Email delivery confirmed in logs

## What to Avoid

- Over-engineering — start with the simplest thing that works
- Hardcoded values that break when accounts change or sites update their UI
- Scripts without error handling
- Running automations without testing them manually first
- Sending empty or malformed briefings — always validate before emailing

## Files in This Workspace

- `/scripts` — Automation scripts (Python, shell, Claude Code commands)
- `/schedules` — Schedule configuration files
- `/logs` — Run logs and output history
