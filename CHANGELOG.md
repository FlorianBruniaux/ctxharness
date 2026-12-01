# Changelog

All notable changes to ctxharness are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). Versioning follows semver.

---

## [Unreleased]

### Changed

- README illustration (2026-12-01): replace the main workflow image with a reviewed paper-and-graphite overview of local checks, optional Claude/project expectations, report outputs and CI policy. Preserve the public prompt, source inventory, native image and review provenance alongside historical diagrams.
- Installation documentation (2026-11-19): announce npm v0.6.0, use the published CLI for README and landing examples, and retain source builds as an alternative.
- Landing publication (2026-11-19): use the verified custom domain `https://ctxharness.bruniaux.com/` for canonical, social metadata, structured entities and sitemap URLs.
- Landing SEO (2026-11-18): generate consistent product metadata, canonical and social links, structured entities, production robots/sitemap and non-indexable preview output. Preserve the demo API and add built-output regression checks. Publication and Google observations remain separate.
- Documentation (2026-11-18): clarify observed consumer CI usage, advisory diagnostic failures, portable-report validation and the separate local profile check. Add CI integration guidance and update the landing's anonymized example. Consumer workflow improvements remain proposals.

## [0.6.0] - 2026-11-17

This release adds explicit profile checks for Claude Code project configuration. [Changes since v0.5.0](https://github.com/FlorianBruniaux/ctxharness/compare/v0.5.0...v0.6.0).

Published to npm on 2026-11-19: [`ctxharness@0.6.0`](https://www.npmjs.com/package/ctxharness/v/0.6.0) and [`@florianbruniaux/ctxharness-core@0.6.0`](https://www.npmjs.com/package/@florianbruniaux/ctxharness-core/v/0.6.0), both tagged `latest`. A fresh-repository check verified anonymous `npx` installation and the published CLI's version, scan behavior and explicit backend expectations.

### Added

- Explicit passive project expectations through `doctor --expect`, requiring Claude/project selection. Bounded JSON contracts check named files and MCP declarations for presence or absence, with unknown requirements blocking only the requested contract. Existing doctor defaults, report v1, portable v1 and snapshot commands retain their behavior.
- Backend/frontend fixture with socle A/B, profile round trips, idempotence, identical-content support renames, local override preservation and negative cases for stale resources and unverifiable inputs. Content oracles remain separate from presence checks. No native client activation or automatic adoption is claimed.

### Fixed

- Report unavailable or oversized MCP evidence as unknown instead of claiming invalid JSON/TOML. Explicit expectations still fail when required evidence cannot be verified.
- Bound instruction, skill, hook and MCP scanner reads and reject special files without blocking. This also protects the existing doctor pass that runs before explicit expectations are evaluated.

### Changed

- The composite GitHub Action builds the CLI from its own source ref and uses that build for the existing documentation drift check.

## [0.5.0] - 2026-10-16

Configuration diagnosis and reusable static evidence for Claude Code and Codex. This version adds portable exports, declared coverage, attributed source sizes and two opt-in extensions while preserving the documentation-drift commands and historical output formats.

[Source tag](https://github.com/FlorianBruniaux/ctxharness/tree/v0.5.0) at commit [`ba963c5`](https://github.com/FlorianBruniaux/ctxharness/commit/ba963c5298926c283b2269bab1c119e57904a3b5). [Changes since v0.4.6](https://github.com/FlorianBruniaux/ctxharness/compare/v0.4.6...v0.5.0).

### Release status

Checked 2026-10-16: the source tag is available. The [binary release workflow](https://github.com/FlorianBruniaux/ctxharness/actions/runs/38861835164) stopped before creating jobs with `startup_failure`. GitHub reported: `Event 'push' is not allowed to trigger Actions workflows.` No GitHub release or downloadable release binaries were created by this run.

Source tagging and npm publication are separate operations. The release workflow contains no npm publishing step; this changelog does not establish npm package availability.

### Validation

- 398 tests passed across 20 suites, including 31 compiled CLI tests; build and TypeScript checks passed on the tagged source tree.
- The locally compiled macOS ARM64 binary reported `0.5.0` and passed 8 inert-fixture CLI checks. The binary-version gate accepted the matching tag and rejected a stale tag.
- Linux and Windows binary builds remain unverified for this tag because the GitHub jobs did not start. Static checks and fixture results do not establish native-host loading, authentication or runtime gains.

### Added

- Passive Claude Code/Codex configuration diagnosis with caller-selected project/global inventory, host profiles, shared-release integrity/parity checks and separately imported runtime declarations.

- README workflow infographic, direct product description, quick-start paths and collapsible reference sections; preserve the distinction between tagged source and published packages.

- Documentation (2026-10-15): add an index, configuration doctor guide and delivery roadmap covering integrated PRs #11 to #14, portable contracts and optional extensions; distinguish source behavior from published releases and static evidence from runtime observations.

- Explicit tool availability diagnostics using caller-supplied PATH/environment, filesystem resolution only and bounded portable results (#9).

- Separate opt-in configuration snapshots and deterministic structural comparisons, without changing documentation snapshot/diff policy (#8).

- Attributed static context-size ledger with exact UTF-8 bytes, explicitly named historical character estimates, physical deduplication and completeness limits (#7).

- Opt-in declared configuration coverage with source states and explicit unsupported/unobserved surfaces; portable exports include bounded coverage (#6).

- Reusable validated doctor v1 report and separately versioned portable export, with closed vocabularies and importable contract fixtures (#5).

- `doctor` hooks layer: `hook-event-unknown` checks event names per host (33 Claude Code events, 12 Codex events), `hook-matcher-ignored` flags a matcher on an event that ignores it, and `hook-handler-unsupported` flags a handler type the event does not run (Codex `prompt` and `agent`, Claude `agent` on `PermissionRequest`). All three report `warn`.

### Fixed

- Build the core library before compiling release binaries, and verify each binary's reported version against its source tag before uploading.

- Resolve relative imports at every hardlink location while measuring each physical body once (#2, review #11).
- Require explicit tool lists for all caller-supplied tool options, while defaults preserve legacy doctor behavior; reuse the foundation v1 tools contract (#9, review #14).

- Enforce static-only snapshot findings, canonicalize all physical aliases against selected roots and reject special-file snapshot inputs without blocking (#8, review #13).

- Validate static ledger segments, references and completeness; retain every import attribution and local physical alias (#7, review #12).
- Share the typed optional tools data contract in foundation v1 so extension exports remain consumable without enabling tool diagnosis (#5, review #14).

- Reject special files without blocking and traverse imports in breadth-first order so physical deduplication preserves all descendants reachable within the depth cap (#2, review #11).
- Keep static budgets incomplete when a discovered instruction disappears or becomes unreadable after inventory (#7).

- Treat only exact numeric `--max-tokens` and `--token-budget` MCP arguments as resource limits; preserve literal credential and environment-fallback detection (#4).

- Validate malformed hook containers, groups and supported handler fields before event semantics; keep omitted, empty and unsupported declarations distinct (#3).

- Bound context imports to caller-selected roots before reading; deduplicate physical files and expose incomplete traversal instead of claiming a complete static budget (#2).

- `doctor` rules layer: `paths` written as a comma-separated string is accepted, and unparsable rule frontmatter reports `claude-rule-frontmatter-invalid` as `warn`, since Claude Code loads such a rule without `paths`.
- `doctor` skills layer: `name` is optional for Claude Code skills (the folder name applies) and required for Codex; name collisions use the effective name; a Claude skill without `description` reports `skill-description-missing` as `warn`.
- `doctor` agents layer: an empty body is accepted, Markdown without `name` reports `agent-documentation` as `not-applicable`, and frontmatter that strict YAML rejects but that still exposes `name` and `description` lines reports `agent-frontmatter-nonstrict` as `warn` instead of a mandatory failure.
- `doctor` hooks layer: exec-form handlers (`args`) resolve `command` as a single executable, and the Codex `[hooks.state]` trust registry is no longer read as an event.
- `doctor` hooks layer: a shell word that joins a quoted variable and a path, such as `bash "$CLAUDE_PROJECT_DIR"/.claude/hooks/x.sh`, now resolves as one path instead of reporting a false `hook-command-unresolved`.
- `doctor` hooks layer: an interpreter script path that still holds a variable or a command substitution after `CLAUDE_PROJECT_DIR` expansion, such as `node "$(git rev-parse --show-toplevel)/x.mjs"`, reports `hook-command-unverified` as `unknown` instead of a false `hook-command-unresolved` failure.

---

## [0.4.6] - 2026-05-06

### Added

- `populate` command: reads your existing `.ctxharness.yml`, scans the declared files for heuristic claims, and suggests (or appends with `--apply`) new assertions for claims not yet covered. Bridges the gap between `init` (creates config from scratch) and keeping the config current as your AI docs evolve.
- `init` now auto-scans existing AI doc files (CLAUDE.md, AGENTS.md, .cursorrules) and generates assertions from detected claims: no more editing a generic template by hand
- `scan` shows a tip at the bottom suggesting `--suggest-config` or `ctxharness init` when no config file exists
- `scan` shows a tip when `.ctxharness.yml` already exists, clarifying that `scan` is single-file discovery while `run` enforces all configured files

---

## [0.4.4] - 2026-05-06

### Added

- `trend` command: cross-run drift score history with sparkline, direction detection (improving/worsening/flat), and per-run table
- Auto-recording to `~/.ctxharness/history.jsonl` after every `run`, `check`, `score`, and `doctor` run
- `--no-trend` flag on `run`, `check`, `score`, and `doctor` to skip recording (useful in CI)

---

## [0.4.3] - 2026-05-06

### Added

- `hookValidity` scanner now warns (`status: warn`) when a hook command in `.claude/settings.json` contains an absolute path (`/Users/`, `/home/`, `/root/`, etc.): breaks portability across machines; use relative paths instead

### Fixed

- `.claude/settings.json` hook commands now use relative paths (`.claude/hooks/...`) instead of hardcoded absolute machine-specific paths

---

## [0.4.2] - 2026-05-06

### Added

- `scan` now follows `@file.md` includes (Claude/Gemini/Cursor convention) up to depth 3: claims in included files are now detected and verified
- `detectIncludes` exported from `@florianbruniaux/ctxharness-core` for programmatic access to include references

### Fixed

- "No verifiable claims found" message now clarifies which included files were also scanned when the target file only contains `@include` references: no longer looks like the scan stopped early

---

## [0.4.1] - 2026-05-05

### Added

- `--exit-zero` flag on `scan`: always exits 0 even when drifts are found; designed for Husky hooks and warning-only CI steps where you want visibility without blocking

### Fixed

- `scan` no longer detects Claude Code slash commands (`/plan`, `/ship`, `/tech:commit`) as file path claims
- `scan` no longer detects URL route patterns without a file extension (`/api/chunk`, `/about/`, `/devs/atlas`) as file path claims
- `scan` no longer detects template placeholder patterns (`{slug}`, `{PR_NUMBER}`, `[owner]`, `<pkgname>`) as file path claims

---

## [0.4.0] - 2026-05-05

### Added

- `scan` command: zero-config heuristic scan of any markdown file; detects semver versions, file paths, and npm scripts in backtick-wrapped text; auto-maps each claim to the right extractor; reports match/drift in a human-readable table
- `--suggest-config` flag on `scan`: generates a starter `.ctxharness.yml` based on detected claims
- `detectClaims`, `verifyClaim`, `scanFile` exported from `@florianbruniaux/ctxharness-core` for programmatic use
- `packageScript` extractor: detects whether an npm script exists in `package.json`, enabling validation of script references in AI instruction files

---

## [0.2.0] - 2026-05-05

### Fixed

- `cargoToml` extractor now supports Cargo workspaces: falls back to `[workspace.package].version` when `[package].version` is absent, and searches `[workspace.dependencies]` in addition to `[dependencies]`, `[dev-dependencies]`, and `[build-dependencies]`

### Added

- `warn` status: `ScanResult` and `AssertionResult` now support `'warn'`; `RunResult` gains `totalWarn`; warn earns 50% of score weight in `computeScore`; reporter shows `⚠ N warn` in yellow
- `note` field on `ScanResult`: optional contextual message shown indented below the mismatch row in text output
- `freshnessScore` scanner: interprets `gitStaleness` commit count; `pass` if commits <= `warnAfter` (default 30), `warn` if <= `failAfter` (default 100), `fail` otherwise
- `prismaModelList` extractor: same as `prismaModel` but returns a JSON array of model names instead of a count; args: `path`
- `trpcRouterList` extractor: same as `trpcRouter` but returns a JSON array of router key names instead of a count; args: `path`
- `coverageRatio` scanner: checks what fraction of a JSON array (from `prismaModelList`/`trpcRouterList`) appears in the file; args: `minRatio` (default 0.8), `valueAllowlist`
- `valueAllowlist` field on assertions: merged with `scannerArgs.valueAllowlist` before calling `coverageRatio`; entity names to skip from coverage computation
- `generatedFrom` field on `files` config: map from file path fragment to source path; files matching are annotated with `generated file; fix in: <source>` note on fail results
- Generated-file detection in runner: first 5 lines of scanned files are checked for `/generated/i`, `/@generated/`, `/DO NOT EDIT/i`, `/auto-generated/i` markers
- `ctxharness snapshot` CLI command: runs all assertions and saves result to `.ctxharness/snapshots/{timestamp}.json` with score and grade
- `ctxharness diff [baseline]` CLI command: compares current run against a saved snapshot; shows score delta, grade change, and per-assertion status changes; exits 1 on score regression

- `constant` extractor: returns a fixed value; placeholder for quality scanners that define their threshold via `scannerArgs`
- `vaguenessPattern` scanner: detects vague AI instruction language ("be careful", "as needed", "use your judgment", etc.), extensible via `scannerArgs.patterns`
- `negativeConstraintDensity` scanner: checks positive:negative instruction ratio meets a minimum threshold (`scannerArgs.minRatio`, default 1.0)
- `contextBudget` scanner: estimates token footprint of a file (chars ÷ 4), fails if above `scannerArgs.maxTokens` (default 3000); designed for `.claude/rules/**/*.md` and `CLAUDE.md`
- `contextBudget` now supports `followImports: true`: resolves `@file.md` chains (up to depth 3) and includes their sizes in the token estimate, making CLAUDE.md budget checks accurate when @-imports are used
- `ruleGlobValidity` scanner: validates that Claude Code rules files have YAML frontmatter; with `requirePaths: true`, also enforces the presence of a `paths:` field for contextual loading
- `prismaModel` extractor: counts `model X {}` blocks in a Prisma schema file; args: `path`
- `prismaEnum` extractor: counts values in a named Prisma enum block; args: `path`, `enum`
- `trpcRouter` extractor: counts registered router entries in a tRPC root file; args: `path`
- `gitStaleness` extractor: counts commits made since a file was last changed; args: `path`; "0" means up-to-date; requires a git repository
- `packageEngines` extractor: reads a version from the `engines` map in `package.json`; args: `field` (default "node"); strips semver operators (`>=22.0.0` → `22.0.0`)
- `tsconfigPaths` extractor: counts path aliases in `tsconfig.json` `compilerOptions.paths`; args: `path` (default "tsconfig.json"); JSONC-aware (strips `//` comments)
- `hookValidity` scanner: validates Claude Code `settings.json` hook entries (matcher non-empty, hooks array non-empty, command present); L3 context assembly
- `backtickEntityPresence` scanner: checks that a named entity appears as `` `entity` `` (inline code) in the doc; args: `entity`
- `skillValidity` scanner: validates `.claude/skills/` files have YAML frontmatter with `name:` and `description:`; args: `requireDescription` (default true)
- `allowlist` field on assertions: list of file path patterns to skip from fail results (marks them `skip`); useful to suppress known-intentional gaps in legacy files (e.g. `CHANGELOG.md`)
- `ctxharness score` CLI command: runs all assertions and reports a 0–100 health score with grade (S/A/B/C/D/F); `pass` and `skip` earn full weight, `fail`/`error`/`no-mention` score 0
- `ctxharness fix` CLI command: auto-fixes version drift in AI doc files; dry-run by default, `--apply` writes changes; replaces wrong version on the exact matched line
- `ctxharness doctor` CLI command: comprehensive health check; categorizes assertions by L1/L2/L3, shows score, lists all issues with location, and recommends remediation
- `--watch` / `-w` flag on `ctxharness run`: re-runs assertions on file changes using `fs.watch` with `recursive: true`; 300ms debounce
- Plugin API (`definePlugin`, `loadPlugin`, `registerExtractor`, `registerScanner`): extend ctxharness with custom extractors and scanners programmatically
- GitLab CI template: `templates/ci/gitlab-ci.yml`
- CircleCI template: `templates/ci/circleci.yml`
- Stack preset: T3 (Next.js + Prisma + tRPC): `templates/presets/t3.yml`
- Stack preset: Next.js App Router: `templates/presets/next-app-router.yml`
- `skip` status in `ScanResult` and `AssertionResult`: allowlisted failures render as `~ N skipped` in the text reporter
- `totalSkip` field in `RunResult`
- 3 new rule fixtures: `rule-with-paths.md`, `rule-no-frontmatter.md`, `rule-frontmatter-no-paths.md`
- 7 new test fixtures: `trpc-root.ts`, `claude-with-imports.md`, `imported-rule.md`, plus model + enum blocks in `schema.prisma`, `settings-valid.json`, `settings-invalid-hook.json`
- 31 new vitest tests (71 total)
- `.claude/skills/eval-rules/`: interactive audit of `.claude/rules/` glob patterns and relevance
- `.claude/skills/eval-skills/`: scored quality audit of all skills in `.claude/skills/`
- `.claude/skills/token-audit/`: context token overhead measurement with prioritized action plan
- `.claude/commands/audit-docs.md`: 30-criteria documentation quality audit with optional file generation

---

## [0.1.0] - 2026-05-01

### Added

- `@ctxharness/core`: config schema (Zod + YAML), 6 extractors, 6 scanners, runner, reporter
- `ctxharness` CLI: `run`, `check`, `init` commands (commander)
- Output formats: `text` (terminal table), `json`, `gha` (GitHub Actions annotations)
- Version normalization: partial mentions (`v22`) match full versions (`22.14.0`)
- GitHub Action wrapper (`action.yml`) with `drift-detected` output
- Husky templates: `post-merge`, `post-checkout`
- CI template: `.github/workflows/ctxharness.yml`
- 31 vitest tests across extractors, scanners, runner

### Extractors

`packageJson`, `packageManager`, `nvmrc`, `fileExists`, `regexScan`, `countMatches`

### Scanners

`inlineRegex`, `codeBlockRegex`, `yamlField`, `jsonField`, `literalInMd`, `pathReference`
