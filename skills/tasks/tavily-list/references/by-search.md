# Building the list by search

Use this method when `tavily_agent_start` is unavailable, or when a very small,
bounded list can be verified directly from a couple of pages.

Use `tavily-search` to search and read pages (load its `SKILL.md` first if
needed). When opening large list pages via CLI, save responses to `.tavily/`
and filter them so raw pages stay out of context.

## Steps

1. Fix the one-sentence inclusion rule, columns (name, website or profile,
   concise description, source URL, plus any user-requested columns), and any
   cap the user stated. If the set has no meaningful boundary ("every
   restaurant"), ask once for the boundary before searching.
2. Search from multiple angles — category terms, directories, roundups, and
   leads surfaced on pages already opened — rather than relying on a single
   query. Extract list pages to pull candidate names and verify inclusion.
3. Assign each candidate a canonical identity: website host without `www` for
   organizations, profile URL (or name + organization) for people, or canonical
   URL for products on a shared host.
4. Merge duplicates sharing an identity, keeping the fuller row and recording
   folded names. If a verified match lacks a website, run one targeted lookup
   for its official site before leaving it blank.
5. Stop when you reach the user's cap or when fresh search angles stop adding
   new verified matches, and record why you stopped.
6. If the user asks for more rows later, search new angles excluding names and
   domains already in the table, append verified additions, and re-merge.

Keep the same columns on every row and leave unverified cells blank.

## Output

Follow the Output section of `tavily-list/SKILL.md`, replacing `Job:` with
`Stop: {reached cap | new search angles added no matches}` and `Query:` with
`Angles: {queries and list pages checked}`.
