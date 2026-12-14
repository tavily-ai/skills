---
name: tavily-research
description: |
  Research a topic in depth with Tavily. Use when a question needs evidence gathered, cross-checked, and weighed across many sources: analyzing a market, policy, technology, or trend, comparing options across criteria, reviewing literature, or investigating an open-ended question in depth. Focused facts or questions answerable in a few searches belong in tavily-search. For CRM records or batch row enrichment use tavily-entity; for a deduplicated table of matching entities use tavily-list; for a recurring check use tavily-monitor.
allowed-tools: Bash(tvly *)
---

# Tavily research

Produce a cited, analytical report when answering well requires synthesizing
many independent sources.

## Choose the path: research agent job vs. direct search

Load `tavily-search` if it isn't loaded yet.

- **Narrow questions (`tavily-search`):** If the question can be answered from
  a single fact or a couple of authoritative pages — even if phrased broadly —
  use `tavily_search` and `tavily_extract` directly. Starting a background
  research job for a small lookup adds unnecessary wait time.
- **Broad or multi-source synthesis (`tavily_agent_start` — default here):**
  Read `references/agent.md` in `tavily-search` and run a research agent job.
  Executing wide multi-subtopic research manually in your own conversation is
  suboptimal: dozens of searches and full-page extracts fill your context
  window with raw noise and crowd out careful synthesis. The research job
  gathers, cross-checks, and condenses evidence in isolated context and returns
  grounded findings with citations.
- **Manual / local-subagent fallback ([by-search](references/by-search.md)):**
  Use [by-search](references/by-search.md) when `tavily_agent_start` is
  unavailable, or when the user explicitly wants local subagents writing
  intermediate `research_notes/` files on disk.

## Steps

### 1. Clarify only true ambiguities

Ask before starting only when a term has conflicting meanings, geography/scope
is unstated in a way that changes the whole investigation, or a named subject
collides across distinct entities. Otherwise start immediately.

### 2. Launch a research job

Call `tavily_agent_start` with a self-contained `query` (omit `entities` and
`fields` so the job runs in `research` mode; pass `output_schema` only when the
caller needs structured JSON instead of a written report):

- Include the full research question, every constraint, date window, region,
  comparison criterion, and out-of-scope boundary from the conversation.
- If this session already ran a research job on the same topic and you are
  extending or deepening it, pass its `session_id`; omit `session_id` for a
  fresh topic.

Wait for completion without running parallel manual searches: if
`tavily_agent_start` launched a background/server-side task, end your turn and
wait for the completion notification — do **not** call `tavily_agent_status`
while it runs. Otherwise (when it returned a JSON `job_id`), poll
`tavily_agent_status` at its default wait as `references/agent.md` in
`tavily-search` describes.

### 3. Verify thin spots without redoing the job

Inspect `result.text` and `result.citations` (or `result.data` and
`result.evidence`). If a specific claim needs an exact primary-page quote or a
narrow gap remains uncovered, run a targeted `tavily_extract` or
`tavily_search` (or a `session_id` follow-up job for a genuinely new angle). Do
not repeat the broad search pass yourself.

### 4. Write and deliver the report

Shape the final answer following `references/report-writer.md` — signpost
headings that state findings, concrete figures in bold, inline `([Source](URL))`
citations strictly from verified URLs, explicit handling of conflicting sources
and open gaps, and a conclusion focused on implications rather than summary.

Write the report once in your reply. Save it to `reports/{title}.md` only when
the user asked for a file, and give the path after the report.
