---
name: tavily-list
description: |
  Build a deduplicated, sourced table of matches for a set using Tavily. The table reflects verified matches found, not an exhaustive census. Use when the user wants a list, directory, or table of entities matching criteria with duplicates removed. For one CRM record or enriching rows the user already has, use tavily-entity. For an in-depth analytical report, use tavily-research.
allowed-tools: Bash(tvly *)
---

# Tavily list

Return verified matches for a set, one row per entity, with duplicates merged.
The table is the deliverable — do not collapse rows into prose, and do not
claim the table is exhaustive.

## When to use a list job vs. direct search

Load `tavily-search` if it isn't loaded yet.

- **Casual handful of examples:** If the user just wants a few quick examples
  or options without strict qualification or custom columns across a set,
  answer directly with `tavily-search` instead of spinning up a background job.
- **Deduplicated table of a set (default here):** Run a list agent job via
  `tavily_agent_start` after reading `references/agent.md` in `tavily-search`.
  Building a verified list manually in your own loop is suboptimal once the set
  requires multiple search angles and per-candidate verification: search calls
  only return top snippets, roundup articles leave inclusion rules and columns
  unverified, and extracting every candidate's page floods your context window.
  Fall back to [by-search](references/by-search.md) when no agent job can run
  or when the whole set comes from one or two known pages.
- **Wrong skill:** If the user already has the entities (one account or a CSV)
  and wants fields filled, use `tavily-entity`. If they want a narrative
  analytical report, use `tavily-research`.

## Steps

1. **Frame the inclusion rule, columns, and any user cap.** Fix a one-sentence
   inclusion rule. Columns always include name, website (or profile), a concise
   description, and source URL, plus any columns the user requested. If the set
   has no meaningful boundary (for example "every restaurant" with no geography
   or niche), ask once to bound it and wait. Otherwise start without asking —
   pass `max_items` if the user stated a target count or cap, and omit
   `max_items` when they did not so the job sizes to the qualifying matches.
2. **Start one list job (`tavily_agent_start`).** Pass a self-contained `query`
   preserving the user's exact intent, names, and conditions (do not narrow or
   reinterpret it), `fields` (`website`, a concise cell `description`, and any
   user-requested columns with their types), and `max_items` if specified.
3. **Wait for the result and read all pages.** If `tavily_agent_start` launched
   a background/server-side task, end your turn and wait for the completion
   notification — do **not** call `tavily_agent_status` while it runs.
   Otherwise (when it returned a JSON `job_id`), poll `tavily_agent_status` at
   its default wait until finished. Once the finished result arrives, page
   through any `paging.next_offset` (`wait_seconds=0`) so no rows are missed.
4. **Assemble rows faithfully.** Copy each entity name and `found` cell value
   as returned without rewording. Mark `tentative` rows `(unconfirmed)` and
   leave non-`found` cells blank. Link each requested column value to its own
   cell `sources`, and put the qualifying source URL under `Source`.
5. **Deduplicate by identity.** Merge rows sharing the same canonical identity:
   website host without `www` for organizations, profile URL (or name +
   organization) for people, or canonical page URL for products on a shared
   host. Keep the fuller row and list merged aliases under `Merged`.
6. **Expand with `session_id` when asked for more.** Start a follow-up job with
   the same `query`, `fields`, and the prior job's `session_id`, setting
   `max_items` above the total rows already returned so the job continues from
   saved state, then deduplicate new rows into the table.

Use `tavily-entity` on returned rows only if the user explicitly asks for full
CRM enrichment on the matches.

## Output

Show the table once in your reply. Write `lists/{title}.md` (sentence case,
concise alphanumeric title) only when the user asks for a saved file, and then
give the file path instead of repeating the table inline.

```markdown
# {Title}

Inclusion: {one sentence}
As of: {YYYY-MM-DD}
Cap: {user cap, or unset}
Job: {how the job ended, such as success or partial}
Rows: {count after dedup}
Coverage: not exhaustive. Reflects verified matches returned by the job below.

| Name | Website | Description | {asked columns} | Source |
|---|---|---|---|---|

## Merged
- {kept name} ← {other names} ({shared website})

## Coverage
Query: {the `query` of each job you ran}
Excluded this pass: {names and websites already kept, or none}
Likely gaps: {parts of the set this pass may not cover}
```
