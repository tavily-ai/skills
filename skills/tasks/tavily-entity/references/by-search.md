# Filling a record by search

Use this method when profiling a single entity (or a couple of entities) where
direct lookups are faster than a background job, or when no enrichment job can
run. Every value must come from a page you read; unverified fields stay blank.

Search and extract as `tavily-search` describes; load it only if it isn't
loaded yet.

## Identify the entity first

People and companies share names. A record that mixes two of them is worse
than an empty one. Isolate the target entity before filling fields:

1. Take the type (company, person, or organization) and every identifier the
   user already gave: a domain, a city, an employer, a title, a product.
2. Search the name and check for collisions (common names, shared product or
   place names, or multiple people).
3. Confirm identity with at least two agreeing identifiers — for a company, the
   name plus its own domain; for a person, the name plus an employer, location,
   or controlled profile whose organization matches.
4. If multiple entities still fit, stop and return the candidates table. Never
   guess the most prominent match or blend facts across candidates.
5. Include the stable identifier (domain or employer) in subsequent searches,
   not the bare name alone.

## Read authoritative sources

Fill fields from primary pages via `tavily_extract` (`tvly extract`), not
search snippets alone:

- Prefer the entity's own site, official profiles, and filings or registries
  for self-published facts (what it does, headquarters, leadership, offerings).
  For a person, prefer the employer's team page or a profile they control over
  people-search aggregators.
- Treat directories, roundups, and data brokers as leads; cite them directly
  only when no primary page states the fact, and note that in the source
  column.
- When authoritative pages disagree on a figure, report the more direct source
  and note the discrepancy rather than averaging.
- Include a published email or phone number only when shown on a page.

Batch the page extracts you need into a single extract call where possible, and
run a targeted news search (with domain or employer) only when recent signals
or a full record are requested.

## Enriching a CSV or table by search

When `tavily_agent_start` is unavailable and you must enrich a table via search:

1. Inspect the rows and requested fields (ask once if fields weren't named;
   confirm before starting if the row count is large).
2. Resolve and read authoritative sources per row; leave ambiguous rows
   `unresolved` with blank fields and a collision note.
3. Write `{name}-enriched-{YYYY-MM-DD}.csv` with a CSV writer containing the
   original columns, new fields, per-field source URLs, and `status` (`filled`
   or `unresolved`), then report counts and the file path.

## Output

Use the Output templates in `tavily-entity/SKILL.md`.
