# Skill: Second Brain Migration

## What This Skill Does

Migrates existing notes from Notion, Obsidian, Apple Notes, text files, or any other system into Open Brain — fully embedded and searchable by meaning.

## When to Use

- After Open Brain setup, if you have notes in another system
- When consolidating knowledge sources into Open Brain

## Process

### Step 1: Verify Connection
- Confirm `capture_thought` tool is available
- If not, stop and tell the user to check their MCP connection

### Step 2: Identify Source
- Ask what system they're migrating from
- Provide export instructions specific to their platform:
  - **Notion:** Export as Markdown & CSV, paste contents of individual pages
  - **Obsidian:** Open vault folder, paste markdown files directly
  - **Apple Notes:** Select All + Copy from each note, paste here
  - **CSV/text files:** Paste contents directly
  - **Multiple systems:** Do one at a time, start with the one with most content

### Step 3: Set Filters
- Ask: "Before we start: is there anything you want to skip? Categories, date ranges, or types of notes?"

### Step 4: Process Content
When content is pasted:
1. **Parse the format** — identify Notion markdown, Obsidian wikilinks, CSV, plain text, etc.
2. **Break into logical chunks** — one self-contained thought per chunk:
   - Short note (1-3 sentences) = one chunk
   - Long note with multiple ideas = split into separate chunks
   - Database row = one chunk per row
   - Meeting note = one chunk per key point/decision
3. **Transform into standalone statements** — make sense without context about the original system, include dates and people names, drop formatting artifacts

### Step 5: Preview and Approve
- Show first 5-10 transformed chunks
- "Check that the meaning is right and nothing important got lost."
- Wait for approval or corrections

### Step 6: Save in Batches
- Use `capture_thought` for each chunk individually
- Confirm after each batch: "Saved [X] thoughts. [Y] remaining."
- After all content: "Migration from [system] complete. Saved [total] thoughts covering [top topics]."

## Rules

- Never invent content — if ambiguous, save the concrete parts and flag what's unclear
- Preserve dates when present — they matter for retrieval
- Preserve people's names — high-value metadata
- Don't save empty, structural, or template content
- Warn about API costs for large migrations (50+ notes)
- Make clear this is a copy, not a move — original system stays intact
