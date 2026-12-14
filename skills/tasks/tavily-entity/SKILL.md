---
name: tavily-entity
description: |
  Fill in a company, person, or organization for a CRM from the web, using Tavily, including a CSV or list of rows the user already has. Identifies the right entity when others share the name, then fills the fields from sourced pages. Use when the user wants to enrich an account, a spreadsheet, or a pasted list of known names, or says "enrich", "CRM", or "who is". For discovering new matches use tavily-list. For a deep comprehensive report use tavily-research.
allowed-tools: Bash(tvly *)
---

# Tavily entity

Resolve an entity — or a batch of known entities — and return sourced CRM
fields. The name is not the identity: confirm which entity it is, keep every
value tied to the page it came from, and leave unverified fields blank.

To discover new entities matching criteria, use `tavily-list`; for an in-depth
analytical report, use `tavily-research`.

## Choose the path: direct search vs. enrichment job

Load `tavily-search` if it isn't loaded yet. Both paths produce the same
sourced output, so pick the one whose effort profile fits the request:

- **Direct search and extract ([by-search](references/by-search.md)):** Best
  when the user asks about **a single entity (or a couple of entities)** —
  whether answering targeted questions or filling one full CRM record. A few
  focused searches and primary-page extracts finish in seconds without
  background-job startup latency.
- **Enrichment agent job (`tavily_agent_start` — read `references/agent.md` in
  `tavily-search` first):** Best when enriching **a batch of entities** (a
  pasted list, a table, or a CSV), or whenever filling the requested fields
  across the inputs would require many separate searches and page reads.
  Manual row-by-row searching across a batch bloats context, slows down
  serially, and increases the risk of mixing colliding names or dropping cell
  sources; a single enrichment job resolves and fills the rows in parallel in
  isolated context. When agent jobs are unavailable, follow
  [by-search](references/by-search.md).

## Running an enrichment job

### 1. Pass identity context into the job

People and organizations share names. The enrichment job disambiguates each row
from what you send, so include every identifier the user already has instead of
sending bare names:

1. Map the entity type to `company`, `person`, or `other` (for non-company
   organizations).
2. Include `url` or `linkedin_url` when given, put row-specific identifiers
   (city, employer, title, product, domain) into `known` as an object (for
   example `{"city": "Austin", "role": "CTO"}`), and put context shared by the
   whole batch (such as industry or cohort) into `query`.
3. Do **not** run manual pre-searches row by row before starting a batch job —
   let the job resolve the rows in parallel. Only pause or run a quick search
   upfront if the entire request is a single bare common name with no other
   clues, returning candidates if it collides.
4. After the job finishes, check each returned `entity` against the identifiers
   supplied. Any row that resolved to a conflicting entity becomes
   `unresolved` with blank fields and a collision note.

### 2. Define typed fields

Request only the fields the user asked for. When they ask for a full CRM
record without naming columns, request:

- **Company / organization:** `website` and `linkedin` (`url`); `description`,
  `industry`, `headquarters`, `funding`, and `revenue` (`string`); `founded`
  (the year) and `employees` (`integer`); `leadership` and `recent_signals`
  (`list`).
- **Person:** `title`, `organization`, and `location` (`string`); `profile`
  (`url`); plus `leadership` or `recent_signals` only if requested.

Add a short `description` on fields whose name could be ambiguous — for example,
`funding` as total raised and latest round, and `recent_signals` as dated
notable events (launches, funding, leadership changes, hiring).

### 3. Enriching a CSV or table of known rows

When the user supplies existing rows in a file or pasted table, enrich those
exact rows without discovering new ones:

1. Inspect the rows and columns. If the user did not specify which fields to
   add, ask once. If the batch is large enough that runtime or spend could
   surprise the user, state the row count and fields and confirm before
   starting.
2. Submit all rows in **one** `tavily_agent_start` enrichment job.
3. Wait for the result: if `tavily_agent_start` launched a
   background/server-side task, end your turn and wait for the completion
   notification — do **not** call `tavily_agent_status` while it runs.
   Otherwise (when it returned a JSON `job_id`), poll `tavily_agent_status` at
   its default wait until finished.
4. Once finished, read any remaining result pages (`paging.next_offset` with
   `wait_seconds=0`). When the user supplied a CSV file, write
   `{name}-enriched-{YYYY-MM-DD}.csv` with a CSV writer: original columns, new
   fields copied verbatim from `found` cells, a source URL column per new
   field, and `status` (`filled` or `unresolved`).

The CSV is the deliverable — reply with the filled count, unresolved count, and
file path rather than pasting every record inline.

## Output (single or few entities)

When the user asked specific questions, answer them directly with a source URL
for each value and skip the template. For a full record, use:

```markdown
# {Name}

type: company | person | organization
identified by: {domain, employer, or other stable identifier}
as_of: {YYYY-MM-DD}

| Field | Value | Source |
|---|---|---|
| website | | |
| description | | |
| industry | | |
| headquarters | | |
| founded | | |
| employees | | |
| funding | | |
| revenue | | |
| linkedin | | |

## People
| Name | Title | Source |
|---|---|---|

## Recent signals
- {YYYY-MM-DD}: {fact} — {url}

## Unknown
- {field}: {what was checked and why it remained unconfirmed}
```

Each value uses its own cell's source URL, with any low-confidence caveat noted
beside the source. For a person, use `title`, `organization`, `location`, and
`profile` in the field table and omit `People` unless requested. Drop fields
that do not apply to the entity type; keep applicable fields that could not be
verified blank in the table and explain them under `Unknown`. Omit empty
sections.

When multiple candidates match and cannot be narrowed to one:

```markdown
# {Query}

| Name | Website | What separates it from the others |
|---|---|---|
```
