# Tools

Scripts that build / validate / scrape the diagnostic data set.

## Planned

- `scrape.py` — fetch the canonical Delphi diagnostic pages from
  docwiki.embarcadero.com, extract code + summary, generate stub JSON files
  to be hand-curated. Respects robots.txt and rate limits.
- `validate.py` — JSON schema check across `data/**/*.json`; fail CI on
  missing required fields or unknown severities/categories.
- `merge.py` — flatten the per-file dataset into a single
  `dist/diagnostics.json` for easy consumption by LSP servers and AI tools.

## Status

Not implemented yet. Help wanted. The v0.1 seed dataset under
`data/compiler/` was hand-written for the highest-traffic codes.
