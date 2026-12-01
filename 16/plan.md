# PLAN: up-beeblum#16 — Rename to up-peeplum

## 1. Goal

Implements the validated spec up-beeblum#16: the coordinated rename to `up-peeplum` — GitHub repo, Python package (`src/up_peeblum`), every tracked reference, the README derivation record replaced by the checked 2026-11-30 phone chain, and the local root/qualifier. PR carries the tree work; the renames execute at cycle end.

## 2. Execution surface

Repository `Brothertown-Language/up-beeblum` (to become `up-peeplum`); branch `feature/rename-up-peeblum` (already cut from trunk 97c0438); store `.issues/16/`. Environment: uv toolchain; the store qualifier follows the checkout directory.

## 3. Items

**Item 1 — Package rename (SC-1, SC-2)**
- **Deliverable:** `src/up_beeblum/` → `src/up_peeblum/`; imports in the five test files; docstrings, the generator-path constant, and the argparser prog name updated; `pyproject.toml` comment + `[project] name = "up-peeplum"`; `uv.lock` regenerated.
- **RED:** the tree carries the old package name (grep hits in src/test/pyproject; suite green — nothing it pins changes).
- **GREEN:** `git mv src/up_beeblum src/up_peeblum` + the name/imports/docstring updates + `uv sync`.
- **Tier marks:** no authored tests; instrument class = fact check + the suite run.
- **Instrument:** `uv run pytest test/ -q` green (the byte-equality test passes unchanged — the generator's output is untouched); grep old-form zero in src/test/pyproject/uv.lock **excluding the provenance markers** (MAP_HEADER's stamp, the module docstrings' ticket references), which are confirmed still present.

**Item 2 — Reference surface + derivation record (SC-2, SC-4)**
- **Deliverable:** README (title, intro title form, Status line, §Provenance record replaced), AGENTS.md (title + qualifier example), ROADMAP.md (title + `#1`/`#3` qualified refs), fixture README header — all to the new name; README's derivation note replaced by the checked 2026-11-30 record (chain + anchors + flagged state).
- **RED:** old-name references stand; the note carries the superseded 2026-11-23 derivation.
- **GREEN:** edit in place per R-3/R-4 — the name surfaces only: README, AGENTS.md, ROADMAP.md, fixture README header, and `.gitignore`'s comment line.
- **Tier marks:** no authored tests; instrument class = fact check.
- **Instrument:** old-form grep over the name surfaces → zero (data provenance markers confirmed still present); read README §Provenance for chain/anchors/flag.

**Item 3 — Fresh-clone proof + renames (SC-1, SC-3, SC-5)**
- **Deliverable:** the executed fresh-clone run on the renamed tree; then `gh repo rename up-peeplum -y`; the local checkout dir renamed; session re-rooted; store synced under the new qualifier.
- **RED:** pre-rename state (repo carries the old name; the checkout dir is up-beeblum).
- **GREEN:** execute the renames in order (tree proof → GitHub rename → local dir → session move → store sync).
- **Tier marks:** no authored tests; instrument class = recorded dispatch evidence (the clone-run output cited in the PR body).
- **Instrument:** clone-run exit 0 + import `up_peeblum`; `gh repo view` name; path-existence of the renamed dir; `local-issues sync` clean.

## 4. Dependency order

Item 1 → Item 2: daisy-chain precondition — each item's commit is the next item's RED precondition, and Item 2's name-surface edits complete the composed SC-2 zero (Item 1's instrument covers src/test/pyproject/uv.lock, Item 2's covers the name surfaces; neither alone reaches the union state). Item 2 → Item 3: the tree lands before the proof, and the renames execute last so the PR carries the renamed tree and the store sync follows the final directory. No cycles.

## 5. Traceability

| Item | SC |
|------|----|
| Item 1 | SC-1, SC-2 |
| Item 2 | SC-2, SC-4 |
| Item 3 | SC-1, SC-3, SC-5 |

Every SC covered; no orphans.

## 6. Verification summary

Fact checks at cycle time (Items 1–2); the recorded fresh-clone dispatch evidence (Item 3, cited in the PR body); no authored tests beyond the standing suite (smoke + the standing #4/#5 suites: test_regenerate, test_conditioning, test_derivation_map, test_goddard_attested, test_provenance — proving the rename green).

## 7. Status boundary

No status fields; loop history in `.issues/16/audit/validation.yaml`.

*Co-authored with AI: OpenCode (huggingface/zai-org/GLM-5.3-Flash)*
