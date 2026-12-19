# CI

GitHub Actions workflow `.github/workflows/lint.yml` — runs on every push/PR that touches `bronze/`, `silver/`, `gold/`, or the config files, plus manual runs.

| Job | Tool | Scope | Config |
| --- | --- | --- | --- |
| Lint SQL | **sqlfluff** (ANSI dialect) | `gold/*.sql` | `.sqlfluff` |
| Lint Python | **ruff** (rules E4/E7/E9/F) | `bronze/*.py`, `silver/*.py` | `ruff.toml` |

Both configs enforce real defects (syntax errors, undefined names, unused variables) rather than formatting style; the excluded rules and the reasoning are documented as comments inside each config. Note: `spark` is declared as a builtin for ruff because the Spark Declarative Pipelines runtime injects it.