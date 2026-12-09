# Contributing to gen25

Thanks for your interest in contributing. This repository is a **public** submodule of
the Active Inference Institute organization — anything merged here is visible to the
public, so please keep the ground rules below in mind.

## Ground rules

- **Public by default.** Never commit private information: local file paths, personal
  tool names, internal workflow details, credentials, or other secrets. If a file
  carries a secrets placeholder, leave it a placeholder.
- **No fabrication.** Documentation must reflect what actually exists in this
  repository. Verify claims against the files on disk before writing them; do not
  invent statistics, links, citations, or features.
- **CC0 licensing.** The repository is dedicated to the public domain under
  [CC0 1.0 Universal](LICENSE). By contributing, you agree that your contribution is
  made available under those terms.
- **Keep metadata accurate.** If you add or remove artifacts, update the `artifacts:`
  list in [`.aii/config.yaml`](.aii/config.yaml) (and bump `meta.updated`) so the
  InstituteOS sidecar reflects repository reality.

## What lives here

This repository contains documentation, the `.aii` sidecar and maintenance Python/shell,
with regressions in `tests/test_maintenance.py` and `tests/test_gnn_conformance.py`.
It has no substantive gen25 course or application sources. CI uses `./run.sh`;
`./run.sh test` runs both regression files. GNN tests require independently reviewed
inputs and prepared runtimes, not a substitute parser or implicit installation.
See [`docs/RUN_GUIDE.md`](docs/RUN_GUIDE.md) and
[`docs/gnn-conformance.md`](docs/gnn-conformance.md).

## GNN producer resources

`tests/test_gnn_conformance.py` exercises the pinned producer with real files,
processes and parser/checker calls. It reads four environment variables:

| Variable | Selects |
| --- | --- |
| `GNN_BOOTSTRAP` | the reviewed standalone bootstrap script |
| `GNN_SOURCE_MANIFEST` | the complete source manifest whose digests the bootstrap verifies |
| `GNN_TEST_SOURCE_ROOT` | the complete `gnn` package matching the manifest |
| `GNN_TEST_SPEC` | the qualified `*.gnn.md` syntax input |

When any of them is unset, the acceptance classes skip with a message naming the
missing variables: `./run.sh check` and `./run.sh test` stay runnable offline
without producer material. That skip is not a pass — `./run.sh gnn` remains
strict and fails when the producer resources are absent. To run the acceptance
tests, also set `GNN_PYTHON` to a prepared interpreter with the pinned parser's
dependencies, and `GNN_TEST_INSTALLED_PYTHON` for the installed-mode selection.

## How to contribute

1. Create a branch off `main`: `git checkout -b <your-branch>`.
2. Make your changes, keeping them scoped and grounded (see ground rules).
3. Run regressions and appropriate gate arms: `./run.sh check` while editing and
   `./run.sh all` before the pull request. After the intended additions/removals are
   admitted to the Git index, run `./run.sh counts` and include the refreshed
   [docs/_generated/COUNTS.md](docs/_generated/COUNTS.md); do not rewrite timings.
4. Commit with a clear conventional message (`docs: ...`, `chore: ...`, `fix: ...`).
5. Open a pull request against `main` and describe what you changed and why.

## Review

Maintainers review pull requests for accuracy, licensing compliance, and scope. Small,
focused PRs are reviewed faster than large ones.
