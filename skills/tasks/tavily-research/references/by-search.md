# Researching by search and subagents

Use this method when `tavily_agent_start` is unavailable, or when the user
explicitly asks for local subagents and intermediate `research_notes/` files in
the workspace.

Search and read pages as `tavily-search` describes (load it first if needed).

## Steps

### 1. Split into non-overlapping subtopics

Decompose the question into distinct subtopics that together cover every angle
without duplicating searches. Carry the user's constraints (dates, geography,
criteria, exclusions) into every subtopic. Size the split to the structure of
the question — separate criteria for a comparison, separate entities or regions
when comparing peers, or distinct mechanisms/stakeholders for an open analysis.

### 2. Gather evidence in parallel

- **With subagents:** Create `research_notes/{title}/` (and `reports/` if a
  saved report was requested) in the working directory, then launch one
  general-purpose subagent per subtopic in the same turn. Give each its
  subtopic, key questions, user constraints, target notes file path, and the
  instruction to read `references/researcher.md` next to this skill first.
- **In a single agent:** Batch independent `tavily_search` calls per subtopic
  in parallel and `tavily_extract` the primary sources worth citing, keeping
  findings and URLs organized without writing intermediate notes files.

### 3. Close thin sections, then write

Run targeted follow-up searches or page extracts for any key question whose
evidence is still thin, then write the final report following
`references/report-writer.md`. Save `reports/{title}.md` only when requested
(or when synthesizing from subagent notes files, where a writer subagent may
draft the file before you return the report and path).
