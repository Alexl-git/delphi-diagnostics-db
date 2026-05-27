# delphi-diagnostics-db

A community-curated, MIT-licensed knowledge base of **every Delphi
compiler/linker/IDE diagnostic** — errors, warnings, hints, info messages,
fatal stops — with short canonical text, plain-language explanations,
common causes, and example fixes.

**Why this exists.** Delphi's diagnostic codes (`E2003`, `W1058`, `H2077`, …)
are well-defined and stable, but the canonical documentation lives behind
search and is mixed with marketing pages. Editors that aren't the bundled
IDE have no curated "hover help" source. AI assistants invent fixes that
don't match the actual cause. **One JSON file per diagnostic code** lets
LSP servers, AI assistants, linters, and IDEs surface the same explanation.

## Schema

Each diagnostic is a single JSON file under `data/<category>/<code>.json`:

```json
{
  "code": "E2003",
  "severity": "error",
  "category": "compiler",
  "summary": "Undeclared identifier '%s'",
  "explanation": "The compiler encountered a name in an expression or declaration that has not been declared as a type, variable, function, procedure, unit, or any other identifier visible in the current scope.",
  "common_causes": [
    "Typo in the identifier name (Delphi identifiers are case-insensitive but spelling must match)",
    "Missing entry in the `uses` clause for the unit that declares the identifier",
    "Identifier declared in a different scope (private/protected member accessed from outside the class)",
    "Identifier declared in `implementation` section of a unit, used by another unit",
    "Identifier shadowed by a later declaration that has gone out of scope"
  ],
  "fix_examples": [
    {
      "before": "procedure Test;\nbegin\n  Writeln(MyValue);  // E2003: Undeclared identifier 'MyValue'\nend;",
      "after": "procedure Test;\nvar\n  MyValue: Integer;\nbegin\n  MyValue := 42;\n  Writeln(MyValue);\nend;",
      "note": "Declare the variable in a `var` block before using it."
    },
    {
      "before": "uses System.SysUtils;\n\nprocedure Show;\nbegin\n  Application.MessageBox(...);  // E2003: Undeclared identifier 'Application'\nend;",
      "after": "uses System.SysUtils, Vcl.Forms;\n\nprocedure Show;\nbegin\n  Application.MessageBox(...);\nend;",
      "note": "Add the unit that declares the identifier to the `uses` clause."
    }
  ],
  "delphi_versions": ["7.0+"],
  "see_also": ["F2613", "H2443"],
  "docs_url": "https://docwiki.embarcadero.com/RADStudio/en/E2003"
}
```

### Field reference

| Field | Required | Meaning |
|---|---|---|
| `code` | yes | The diagnostic id — e.g. `E2003`, `W1058`, `H2077`, `F2613` |
| `severity` | yes | `fatal` \| `error` \| `warning` \| `hint` \| `info` |
| `category` | yes | `compiler` \| `linker` \| `ide` \| `runtime` |
| `summary` | yes | The short canonical text the compiler emits. May contain `%s` placeholders. |
| `explanation` | yes | Plain-language explanation of what the code means. 1–3 sentences. |
| `common_causes` | recommended | Bulleted list of typical root causes |
| `fix_examples` | recommended | One or more `{before, after, note}` triples showing a fix |
| `delphi_versions` | optional | Version range — e.g. `["7.0+"]`, `["XE-10.4"]` |
| `see_also` | optional | Related codes |
| `docs_url` | optional | Upstream documentation URL |

## How to consume

### From an LSP server
At server startup, load `data/**/*.json` into an in-memory map keyed by
`code`. When the compiler emits a diagnostic, look up the code and return
the explanation + first example in the LSP `Diagnostic.message` /
`textDocument/hover` response.

### From an AI assistant
Same: include the loaded JSON as a tool the AI calls when it sees a Delphi
error code in user output. Returns the curated explanation instead of
hallucinating one.

### From a Delphi linter
After parsing the compiler output (or `dcc32 -B` log), enrich each error
line with the curated explanation. Particularly valuable for `H` and `W`
codes that are otherwise ignored by developers.

## Status

**Alpha / v0.1.** This is a seed — a handful of well-known codes are
populated by hand. The bulk of entries will be scraped from
docwiki.embarcadero.com by `tools/scrape.py` (planned) and then curated.

Contributions welcome — open a PR with new entries or improvements.

## License

MIT for the structured data and curated explanations. See `LICENSE` for the
note on what may or may not be derivative work.
