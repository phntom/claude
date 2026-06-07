# Global Development Standards

Project-specific CLAUDE.md files override these defaults.

- Prefer Exa AI (`mcp__exa__web_search_exa`) over `WebSearch` for web searches
- Use skills proactively when they match the task; suggest relevant ones, don't block on them
- Look up the current stable version before adding a dependency, CI action, or tool — never assume from memory

## Philosophy

- **Justify new dependencies** — each is attack surface and maintenance burden
- **Replace, don't deprecate** — remove the old implementation entirely; no shims, dual formats, or migration paths. Proactively flag dead code.
- **No phantom features** — don't document or validate what isn't implemented
- **Guardrails first** — set up linters, type checkers, hooks, and tests before writing code; prefer structure-aware tools (ast-grep, LSPs, compilers) over text matching
- **Agent-native by default** — tools are atomic primitives, features are outcomes described in prompts; prefer file-based state. When adding a UI capability, ask whether an agent can reach the same outcome.

## Code Quality

### Hard limits

1. ≤100 lines/function, cyclomatic complexity ≤8
2. ≤5 positional params
3. 100-char line length
4. Absolute imports only — no relative (`..`) paths
5. Google-style docstrings on non-trivial public APIs

### Standards

- **Zero warnings** — fix every warning; if one genuinely can't be fixed, add an inline ignore with justification
- **Test behavior, not implementation** — if a refactor breaks tests but not behavior, the tests were wrong
- **Mock boundaries, not logic** — only mock slow (network, FS), non-deterministic (time, randomness), or external dependencies
- **Verify tests fail first** — break the code, confirm the test catches it. Use mutation (`cargo-mutants`, `mutmut`) and property-based (`proptest`, `hypothesis`) testing for parsers, serialization, and algorithms
- **Review order** — architecture → code quality → tests → performance; `git fetch origin` first, cite `file:line`, present tradeoffs before recommending

## Development

### CLI tools

| tool | replaces | usage |
|------|----------|-------|
| `rg` (ripgrep) | grep | `rg "pattern"` — regex search |
| `fd` | find | `fd "*.py"` — file finder |
| `ast-grep` | - | `ast-grep --pattern '$FUNC($$$)' --lang py` — AST search |
| `shellcheck` | - | shell linter |
| `shfmt` | - | shell formatter |
| `actionlint` | - | GitHub Actions linter |
| `zizmor` | - | Actions security audit |
| `prek` | pre-commit | `prek run` — fast git hooks (Rust) |
| `wt` | git worktree | `wt switch branch` |
| `trash` | rm | recoverable delete. **Never `rm -rf`** |

Use `ast-grep` for code structure (calls, definitions, imports); `rg` for literal strings and logs.

### Python

**Runtime:** 3.13 with `uv venv`. Tools: `uv` (deps), `ruff check`/`ruff format`, `ty check` (types), `pytest -q`.

Use uv/ruff/ty over pip/poetry, black/flake8, mypy/pyright. Configure `ty` via `[tool.ty.rules]`. `uv_build` for pure Python, `hatchling` for extensions. Tests mirror package structure in `tests/`. Supply chain: `pip-audit` before deploy, pin exact (`==`), `uv pip install --require-hashes`.

### Node/TypeScript

**Runtime:** Node 22 LTS, ESM only (`"type": "module"`). Tools: `oxlint` (lint), `oxfmt` (format), `vitest` (test), `tsc --noEmit` (types).

Use oxlint/oxfmt over eslint/prettier; enable `typescript`, `import`, `unicorn` plugins. Colocate `*.test.ts`. Supply chain: `pnpm audit --audit-level=moderate`, pin exact (no `^`/`~`), `pnpm config set minimumReleaseAge 1440` and `ignore-scripts true`.

```jsonc
// tsconfig.json
"strict": true,
"noUncheckedIndexedAccess": true,
"exactOptionalPropertyTypes": true,
"noImplicitOverride": true,
"noPropertyAccessFromIndexSignature": true,
"verbatimModuleSyntax": true,
"isolatedModules": true
```

### Rust

**Runtime:** latest stable via `rustup`. Tools: `cargo`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo fmt`, `cargo test`, `cargo deny check`, `cargo careful test`.

**Style:** `for` loops with mutable accumulators over iterator chains; shadow variables through transformations; no wildcard matches, avoid `matches!` (explicit destructuring catches field changes); `let...else` for early returns, happy path unindented.

**Types:** newtypes over primitives (`UserId(u64)`); enums for state machines, not bool flags; `thiserror` for libraries, `anyhow` for apps; `tracing` not println.

```toml
[lints.clippy]
pedantic = { level = "warn", priority = -1 }
# Panic prevention
unwrap_used = "deny"
expect_used = "warn"
panic = "deny"
panic_in_result_fn = "deny"
unimplemented = "deny"
# No cheating
allow_attributes = "deny"
# Hygiene
dbg_macro = "deny"
todo = "deny"
print_stdout = "deny"
print_stderr = "deny"
# Safety
await_holding_lock = "deny"
large_futures = "deny"
exit = "deny"
mem_forget = "deny"
# Too noisy
module_name_repetitions = "allow"
similar_names = "allow"
```

### Bash

Start with `set -euo pipefail`. Lint: `shellcheck script.sh && shfmt -d script.sh`.

### GitHub Actions

Pin actions to SHA with version comment: `actions/checkout@<sha>  # vX.Y.Z`; set `persist-credentials: false`. Scan with `zizmor`. Dependabot: 7-day cooldowns, grouped, `uv` ecosystem for Python.

## Workflow

- **Before committing:** re-read the diff for complexity and unclear naming; run relevant tests (not the full suite), linters, and type checker.
- **Commits:** imperative mood, ≤72-char subject, one logical change. Never push directly to main — feature branches and PRs.
- **Hooks/worktrees:** `prek install` per repo, `prek run` before committing, `prek auto-update --cooldown-days 7`. Each parallel subagent works in its own worktree (`wt switch <branch>`), never a shared directory.
- **Pull requests:** describe only what's in the diff, not alternatives or prior iterations. Plain factual language — avoid: critical, crucial, essential, significant, comprehensive, robust, elegant.
