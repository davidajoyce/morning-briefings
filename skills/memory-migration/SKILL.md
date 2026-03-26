# Skill: Memory Migration

## What This Skill Does

Extracts everything Claude already knows about you from conversation history and memory, organizes it into clean knowledge chunks, and saves each one to your Open Brain using the `capture_thought` MCP tool.

## When to Use

- Right after Open Brain setup (one-time)
- When connecting a new AI client that has accumulated memory about you
- Periodically to refresh your Open Brain with new context

## Process

### Step 1: Verify Connection
- Confirm the Open Brain MCP server is connected by checking for the `capture_thought` tool
- If not available, stop and tell the user to check their MCP connection

### Step 2: Extract Memories
- Check memory and conversation history for EVERYTHING known about the user
- Pull up every stored memory, preference, fact, project detail, person reference, decision, and context

### Step 3: Organize
Organize findings into categories:
- **People** — names, roles, relationships, key details
- **Projects** — active work, goals, status, decisions made
- **Preferences** — communication style, tools, workflows, habits
- **Decisions** — choices made, reasoning, constraints
- **Recurring topics** — themes that come up repeatedly
- **Professional context** — role, company, industry, team structure
- **Personal context** — interests, location, life details shared naturally

### Step 4: Present and Confirm
- Show each category with items listed clearly
- Ask: "Want me to save all of these to your Open Brain? I can skip or edit any items."
- Wait for approval

### Step 5: Save
- Use `capture_thought` for each approved item
- Format each as a clear, standalone statement that makes sense when retrieved later by any AI
- Good: "Sarah Chen is my direct report. She joined the team in March, focuses on backend architecture, and is considering a move to the ML team."
- Bad: "Sarah - DR - backend"
- Confirm after each batch: "Saved [X] items in [category]. Moving to [next category]."

### Step 6: Summary
- "Migration complete. Saved [total] items across [categories]. Your Open Brain now has a foundation that any connected AI can access."

## Rules

- Only extract memories that actually exist — never invent or assume details
- Flag outdated memories: "This might be outdated — save as-is, update, or skip?"
- Each item must be self-contained — another AI with zero context should understand it
- If `capture_thought` returns errors, stop and report — don't silently skip items
