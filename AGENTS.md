# AGENTS.md
 
This file provides guidance to coding agents when working with code in this repository.
 
## Repository
 
`github.com/remnestal/albstractions` — a collection of lightweight, general-purpose Go utility modules.
 
## Structure

- The root directory contains no Go code — only submodules (each with their own `go.mod` and independent semver lifecycle).
- Each submodule is an independent Go module under `github.com/remnestal/albstractions/<name>`.
 
## Environment

This is a public GitHub repo under `github.com/remnestal/albstractions`. Modules are published through the Go module proxy, so tags are permanent once fetched.

## Commands

### Task runner

A root `Taskfile.yml` runs lint/test/fmt/tidy across every module (modules are
discovered dynamically, so new ones need no Taskfile edits).

```bash
task verify        # lint, test (-race), and require fmt/tidy clean — the commit gate
task fmt           # apply gofmt across every module
task tidy          # apply go mod tidy across every module
task hooks:install # one-time per clone: enable the versioned pre-commit hook
```

golangci-lint reads the root `.golangci.yml`, found by walking up from each
module directory, so `task lint`, CI and a bare `golangci-lint run ./...` in a
module all use it. Beyond the standard linters it enforces the Testing
Conventions below: `paralleltest`/`tparallel` for `t.Parallel()`, `thelper`,
`usetesting`, and `testifylint` (including `go-require`, no `require` off the
test goroutine). `go-require` checks `go` statements only, not
`sync.WaitGroup.Go` bodies, so review still covers those.

`task hooks:install` points `core.hooksPath` at `.githooks/`, whose `pre-commit`
hook runs `task verify`. Bypass for WIP with `git commit --no-verify`.

### Raw commands (no task runner)

```bash
# Run all tests across all modules
find . -name go.mod | xargs -I{} dirname {} | xargs -I{} sh -c 'cd {} && go test ./...'
 
# Run tests for a single module
cd certkit && go test ./...
 
# Run a single test
cd certkit && go test ./keyloader -run TestFunctionName
 
# Run a single subtest
cd certkit && go test ./keyloader -run TestFunctionName/subtest_name
 
# Run tests with race detector (always do this before tagging)
cd certkit && go test -race ./...
 
# Lint a module
cd certkit && golangci-lint run ./...
 
# Lint all modules
find . -name go.mod | xargs -I{} dirname {} | xargs -I{} sh -c 'cd {} && golangci-lint run ./...'
```

## Adding a New Module
 
1. Create a new directory at the repo root: `mkdir <module>`
2. Initialise the module: `cd <module> && go mod init github.com/remnestal/albstractions/<module>`,
   then set the Go version floor with `go mod edit -go=1.N.0`.
3. Follow the package layout conventions below.
4. Copy the root `LICENCE` into `<module>/LICENCE`. A module's published zip
   contains only its own subdirectory, so a licence at the repo root is invisible
   to pkg.go.dev and it will withhold the documentation as unlicensed.
5. Create `<module>/README.md` following the shape in Package Layout below.
6. Add the module to the modules table in the root `README.md`.
7. Start versioning from `v0.1.0`.

Dependabot needs no edit — `.github/dependabot.yml` matches modules by glob.

## Inter-Module Dependencies

No module currently depends on another (`mtls`, `pki`, and `keyloader` are all
packages inside the single `certkit` module, not separate `go.mod` roots).

If a future module does depend on another, when working locally:
 
- Use `replace` directives in `go.mod` to point at local paths during development.
- **Remove all `replace` directives before tagging a release** — they must not appear in published modules.
- Keep the dependency graph acyclic. If a circular dependency is tempting, it is a sign the boundary is wrong.

## Package Layout
 
- Each module's root package exposes the primary API.
- Each module ships a `README.md` at its root. Its job is to advertise what the
  package offers, not to restate godoc. Godoc is the exhaustive per-symbol
  reference; the README should make a reader realise a capability exists. The
  shape is:
  1. Purpose and install command.
  2. A short overview of the core interface or type.
  3. Two or three substantial usage scenarios, each carrying several features at
     once. Prefer few realistic examples over one micro-snippet per option, and
     leave composition for the reader to infer.
  4. An options/API reference table, which is where the long tail of options
     goes without spawning more snippets.
  5. A short section on genuinely surprising semantics, where any exist.
- READMEs carry a pkg.go.dev badge under the title, not a closing reference
  link, and are written without hand-wrapped prose: one physical line per
  paragraph or list item, letting the renderer wrap.
- Every code block in a README must compile against the current API. When an
  exported signature changes, update the module README in the same change.
- `<module>/mock/` sub-packages provide test doubles intended for import in *other* projects — use these when the real implementation is too heavy for unit tests.
- Do not put shared helpers in the root of the repo — if something is needed by multiple modules, it either belongs in its own module or indicates the modules should be merged.

## Git Workflow

All work happens on a short-lived branch — never directly on `main`. Branch
first, then make changes.

Branches are named `<type>/<short-topic>`, using the same types as the commit
messages below: `feat/cache-items-context`, `fix/pki-expired-root`,
`docs/mtls-handshake`, `refactor/cache-constraint`.

**Fixes are atomic.** A `fix` commit contains the change and the test that
proves the bug cannot come back, together. The test must fail without the fix
and pass with it, so the commit is its own evidence. Do not split a fix from its
regression test across commits.

**Rules for agents:**
- Never commit unless explicitly asked. Leave changes in the working tree so
  they can be reviewed and tried out first.
- Never push, never tag, never merge to `main`. These are the human's calls,
  every time, even if the work looks finished and `task verify` is green.
- "Commit this" means commit only. It is not permission to push or tag.
- Approval to commit once does not carry over to the next change.
- "Open a PR" covers pushing the branch and opening the PR, nothing more. CI
  only runs for pull requests into `main` and pushes to `main`, so a PR is how a
  branch gets gated; pushing the branch alone does not start CI.

**Pull requests.** A PR is the traceable record of what was merged into `main`
and why, and it brings the CI gate with it. The commits carry the detail, so
keep the PR brief. The title is the first line of the commit for a
single-commit branch. For several commits it is a short, plain description of
the whole change, without a semantic `<type>(<module>):` prefix. The description is:
- An optional one- or two-sentence introduction, only when the commits are a
  batch whose shared context deserves a line.
- A list of the commits in the PR, one per line, each leading with its short
  hash so it links to the commit.

Do not restate the diff, the rationale already in the commit bodies, or a test
plan.

A branch is merged into `main` by the human once the change has been tried in
practice. Tags are cut on `main` after the merge, never on the branch.

**Cleanup.** Once the branch is merged, delete it both locally and on the
remote, then switch back to an up-to-date `main`:

```bash
git checkout main && git pull --ff-only
git branch -d <type>/<topic>
git push origin --delete <type>/<topic>   # skip if GitHub already deleted it
git fetch --prune
```

GitHub may delete the remote branch on merge; `git push origin --delete` then
reports that the ref does not exist, which is fine. Use `-d`, not `-D`, so git
refuses to drop a branch that is not fully merged.

## Release & Tagging

Releases are cut by the human, on `main`, after a change branch has been
merged. This section is reference material — it is not a cue to tag.

Modules are tagged independently using the format `<module>/vX.Y.Z` (e.g. `certkit/v1.2.0`). Go's toolchain resolves these natively.
 
**Preconditions for a release:**
1. The change has been merged to `main` from its `<type>/<topic>` branch.
2. All `replace` directives removed from `go.mod`.
3. `go mod tidy` has been run.
4. `go test -race ./...` passes.
5. `golangci-lint run ./...` is clean.
6. Tag format: `git tag <module>/vX.Y.Z && git push origin <module>/vX.Y.Z`

Follow semver strictly:
- **Patch** (`v1.0.x`): bug fixes, no API change.
- **Minor** (`v1.x.0`): new backwards-compatible functionality.
- **Major** (`vX.0.0`): breaking API change. For v2+, the module path must include the major version suffix (e.g. `github.com/remnestal/albstractions/certkit/v2`).
 
Do **not** retag an existing version. If something was wrong, release a new patch.

### Go version floor

Every module declares the oldest Go release the Go team still supports, as
`go 1.N.0` (currently `go 1.26.0`), unless a feature it ships needs a newer one.
Code and tests must not use APIs newer than the declared version.

To bump the floor, run `go mod edit -go=1.N.0` and `go mod tidy` in every module
in one change. Never add a `toolchain` line: it overrides the `go` line, and CI
would stop testing the floor.

A newer local toolchain does not catch standard-library APIs above the floor.
CI tests each module on its declared version; locally, run
`GOTOOLCHAIN=go1.N.0 go test ./...`.

## Design Principles
 
**API shape:**
- Mandatory arguments belong in function signatures, not option structs (structs provide no type safety for zero values).
- Optional configuration uses the `(opts ...Option)` variadic pattern.
 
**Security and robustness are first-class** alongside simplicity and ease of use.
 
**Module independence:** each module's API must be complete and well-designed on its own merits — no module should expose a half-baked API just to power another module in this repo. Composition between `albstractions` modules is perfectly fine and encouraged when there is a clear fit — this is how the ecosystem grows coherently. Keep the dependency graph acyclic; a circular dependency is a sign the boundary is wrong.

## Comments & Godoc

- Every exported symbol must have a doc comment.
- Comments start with the symbol name: `// Retry executes f up to n times...`
- Doc comments begin with a single high-level summary line.
- Additional detail goes in one or more note blocks below the summary, each separated by an empty comment line (`//`). Example:
  ```go
  // Retry executes f up to n times, returning the last error.
  //
  // Between attempts it waits according to the configured backoff.
  // A zero n is treated as a single attempt.
  //
  // Retry is safe for concurrent use.
  func Retry(n int, f func() error) error { ... }
  ```
- `Panics if …`, `By default …`, and `Default: …` caveats are their own note block, never appended to the summary line.
- Document the *why* or non-obvious behaviour, not what the signature already says.
- Cross-references to other exported symbols use godoc `[Symbol]` doc-link syntax.
- In prose, use ASCII `<=` / `>=` / `< 0`, not `≤`/`≥`.
- Do not use decorative banner/separator comments (`// ----`); rely on godoc structure and file organisation.
- Package-level comments should describe purpose and typical usage in 2–3 lines; no need for a full example unless the API is non-obvious.
- Unexported symbols: comment only when the logic is non-trivial.

## Commit Messages
 
Use semantic commit messages with a module scope: `<type>(<module>): <description>`.

**Examples:**
- `fix(pki): handle expired root CA gracefully`
- `docs(mtls): clarify mTLS handshake example`

Common types: `feat`, `fix`, `chore`, `refactor`, `test`, `docs`.

## Testing Conventions
 
- Use `testify/assert` (non-fatal) and `testify/require` (fatal on failure).
- Group tests by the function or method under test: one top-level `TestFoo` per exported symbol, with behaviour cases as `t.Run` subtests inside it.
- Each subtest lives in its own `t.Run(...)` block with a concise descriptive name explaining the expected behaviour.
- All tests must be parallelisable — call `t.Parallel()` at the top of every test and subtest.
- Use table-driven tests when multiple cases share the same structure but differ only in inputs/outputs.
