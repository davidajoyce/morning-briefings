# Skill: Thread Drafter

## What This Skill Does

Creates Twitter/X thread drafts based on research findings, personal insights, or topics the user wants to share.

## When to Use

- The user wants to turn a briefing insight into a thread
- The user has a take on something trending
- The user wants to share a tool, workflow, or discovery

## Input

- Topic or angle (from the user or from a briefing)
- Reference material (posts, articles, personal experience)
- The user's voice and style from `/references/style-guide.md`

## Output Format

```markdown
# Thread Draft: [Topic]

**Angle:** [one sentence — what's the hook?]
**Target:** [who is this for?]
**Length:** [estimated tweet count]

---

## Tweet 1 (Hook)
[The opening tweet. Must stop the scroll. No "Thread:" prefix.]

## Tweet 2
[Build on the hook. First piece of substance.]

## Tweet 3-N
[Continue the thread. Each tweet should stand alone but flow together.]

## Final Tweet (CTA)
[What do you want people to do? Follow, bookmark, reply, check a link?]

---

**Notes:** [any context about timing, who to tag, what to link]
```

## Voice Guidelines

- First person, conversational
- Short sentences. Punchy.
- Specific numbers, names, and tools — not generic advice
- Okay to be opinionated
- No hashtag spam (1-2 max if any)
- No "Let's dive in" or "Here's the thing" openers

## Rules

- Hook tweet must work as a standalone post
- Each tweet should be under 280 characters
- Don't start threads with "Thread:" — just start talking
- Include line breaks between sentences for readability on mobile
- Save drafts to `/content/drafts/thread_topic-slug_draft.md`
