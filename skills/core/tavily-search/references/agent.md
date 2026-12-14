# Using agent jobs well

An agent job (`tavily_agent_start` + `tavily_agent_status`) runs an autonomous
research, list-building, or enrichment workflow on Tavily's side. It executes
the web searches, page reads, entity resolution, and verification in its own
isolated workspace and returns only the final grounded output — either a table
of entities with per-cell sources or a cited research answer.

## When an agent job is optimal vs. suboptimal

Choose based on **fan-out and context pressure**, not rigid count rules:

- **Offload to an agent job** when finishing the task accurately requires
  exploring many angles, verifying candidates one by one, filling structured
  columns across a batch of entities, or synthesizing evidence across a wide
  body of sources. Doing high-fan-out work manually in your own loop is
  suboptimal: raw page extracts crowd your context window, serial turns add
  latency, listicles tempt unverified rows, and per-cell citations get dropped.
- **Stay with `tavily_search` and `tavily_extract`** when you can answer
  directly in a handful of targeted searches and page reads — checking a fact,
  reading known pages, naming a few quick examples, or profiling one entity (or
  comparing a couple) from primary pages. An agent job takes one to several
  minutes to start, run, and settle; using it for low-effort work pays that
  wait time without improving the answer.

When `tavily_agent_start` is unavailable or returns an account/capability
error, fall back to the search workflow (`references/by-search.md` in
`tavily-list`, `tavily-entity`, or `tavily-research`). Mention in one sentence
in your final reply why no job ran, and do not mention it before then.

## Pick the kind of job

The arguments passed to `tavily_agent_start` select the job kind (returned in
`kind`):

- **List job (`query` + `fields`, optional `max_items`):** Discovers and
  verifies entities matching `query` and fills `fields` for each one
  (`result.items`). Pass `max_items` when the user asked for a specific cap or
  target count; omit it when they did not so the job sizes to the qualifying
  matches.
- **Enrichment job (`entities` + `fields`, optional `query`):** Fills `fields`
  for entities you already have (`result.rows`). Pass row-wide context (such as
  the shared industry or time window) in `query`. Send each entity as a name or
  an object `{name, type, url, linkedin_url, known}`, where `type` is
  `company`, `person`, or `other` and `known` is an object of facts already on
  hand (for example `{"city": "Austin"}`). Let the job resolve rows in parallel
  instead of pre-searching every entity yourself.
- **Research job (`query`, optional `output_schema`):** Investigates an
  open-ended, comparative, or multi-source question without a fixed entity list.
  Omit `fields` (passing `fields` without `output_schema` starts a list job).
  Returns `result.text` and `result.citations`, or `result.data` and
  `result.evidence` when `output_schema` is provided.

## Brief the job clearly

The job sees only what you send:

- Make `query` self-contained. Preserve the user's intent, names, time bounds,
  and conditions verbatim — do not narrow, widen, or pre-interpret them.
- Give each requested field a `type` (`string`, `integer`, `number`, `boolean`,
  `date`, `url`, `email`, `enum`, `list`) and add a `description` whenever a
  field name could be read two ways (for example whether `founded` means a year
  or a full date) or when free text should stay concise enough to fit a table
  cell.
- Request only the fields the user needs; every returned cell adds its value,
  note, and source URLs to your context.

## Wait cleanly, and never start twice

How you wait depends on what `tavily_agent_start` returns:

- **If `tavily_agent_start` started a background/server-side task:** Tell the
  user once that the job is running and **end your turn**. Do **not** call
  `tavily_agent_status` while the task is running (not even with the task
  UUID), and do not run parallel `tavily_search` calls for the same task. Wait
  for the task completion notification; only call `tavily_agent_status`
  afterwards with `wait_seconds=0` if the finished result has
  `paging.next_offset` or needs `include_snippets=true`.
- **Otherwise (when `tavily_agent_start` returned a JSON `job_id`):** Tell the
  user once that the background job is running and can take a few minutes, then
  poll `tavily_agent_status` with `job_id` at its default `wait_seconds` until
  `status` is no longer `queued` or `running`:
  - **Do not pass `offset` or `limit` while running**, and do not lower
    `wait_seconds` into rapid short polls.
  - **Do not answer from `partial_result`.** Running previews have truncated
    values, omit sources, and can still change order or membership.
  - **Do not run parallel `tavily_search` calls** for the same task while
    waiting.
  - **Never start a duplicate job** if a status call errors; call
    `tavily_agent_status` again with the same `job_id`.

## Read the whole result

Check both `status` (`succeeded`, `budget_exhausted`, `failed`, `cancelled`)
and `result.status`. Use whatever grounded output came back, and tell the user
if the job stopped early or `result.status` is anything other than `success`.

- **Tables (`result.items` for list, `result.rows` for enrich):** When
  `paging.next_offset` is present, call `tavily_agent_status` with that
  `offset` and `wait_seconds=0` until no `next_offset` remains. Keys in `cells`
  starting with `_` (such as `_match`) explain why the row matched and are not
  data columns. Use only cells with `status == "found"`, copying values without
  rewording so they stay faithful to their `sources` URLs. Leave non-`found`
  cells blank — never fill gaps from memory. Mark `tentative` rows clearly, and
  pass on cell `note` caveats when confidence is weak. `entity.url` may be a
  third-party reference page; ask for a `website` field when you need the
  entity's own site. Set `include_snippets=true` (optionally scoped with
  `offset`/`limit`) only when exact source wording is needed.
- **Research (`result.text` + `result.citations`, or `result.data` +
  `result.evidence`):** Ground every claim in the returned citations/evidence.
  If a minor detail needs an exact quote or spot check, extract that specific
  cited URL rather than re-running broad searches.

## Build on a finished job with `session_id`

Every job returns a `session_id`:

- **Reuse `session_id`** when continuing the same work: asking for more list
  rows (same `query` and `fields` with a higher `max_items` that includes the
  rows already returned), adding new columns to existing entities (`entities` +
  only the new `fields`), following up on a finished research run, or resuming
  a `budget_exhausted` job (ask the user first before spending another budget).
- **Omit `session_id`** for a new or independent request — jobs sharing a
  `session_id` run serially.

For exact parameters, read the tool schema.
