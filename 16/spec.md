# SPEC: Rename to up-peeplum — repo, package, references, derivation record

## 1. Intent and Executive Summary

**Problem Statement:** The repository and package carry the name `up-beeblum`/`up_beeblum`, derived 2026-11-23 as "Up-Beeblum" — a respelling that kept the letter b in a common-noun loan and read the title vowel by English-phonemic import. The developer's challenge (2026-11-30) established both against the orthography's own rules; the bar-checked derivation is **`up-peeplum`** (/ˈpiːpləm/: every phone WLRP-native), and the name must become `up-peeplum` everywhere.

**Root Cause / Motivation:** The name is the project's own face (README title, GitHub repo, package, qualified references); it must match the WLRP orthography under the language's own rules — imported words fit the language, and the era orthography's pronunciation rules are checkable in the sibling repos (they were: the checked derivation rests on them).

**Approach Chosen:** One coordinated rename — GitHub repo, Python package, every tracked reference, and the README's derivation record replaced by the checked 2026-11-30 phone chain (b/p as one lenis phoneme → p both positions; stressed colonial i → /iː/ per the era vowel table; unstressed schwas → u; the possessive up- per the prefix rules), anchored to the card/table rows and flagged for the honest gap (no source attests this loan's pronunciation directly).

**Alternatives Considered & Why Discarded:**
- `up-puplum` (all-schwa reading) — discarded: the era vowel table reads stressed-root i as /iː/ (the `pish` row), not schwa; the schwa reading was the developer's intermediate correction superseded by the checked rules.
- Keeping `up-beeblum` with a softened note — discarded: the b's contradict the labial-stop rule and the name is the project's face; a wrong-derivation name with a caveat is still a wrong name.
- Kept-whole loan (`Bible`) in the name — discarded: the name's subject is the title's possessed form, not the bare loan; the derivation record documents the kept-whole practice as context.

**Key Design Decisions:**
- The derivation record (2026-11-30) governs: b → p, both positions (one lenis phoneme — the card's `p | /p/ ~ /b/` row, the Brinton stop-voicing note, the writing-systems `-baug` → `-pâq` row); stressed colonial i → /iː/ → `ee` (the vowel table's long-i row + the revival's *Mâseepee* precedent); unstressed schwas → `u` (`apun` precedent); `up-` per the prefix rules (u- before labial-initial stems).
- Honest flag retained: no source attests the loan's pronunciation directly — the reading is the rules' best-effort, marked as such in the README record.
- Package rename follows the repo name (`up_peeblum`) — the package is a reference to the same name; tests import it; the lockfile regenerates.

**User Intent / Original Prompt** (verbatim): "up-bleeblum does not match the orthography for wampanoag?" (2026-11-30); "is not 'b' a 'p' in algonquian derived languages as 'b' and 'p' are treated as the same sound? then there is the issue with the vowels you selected." (2026-11-30); "wampanoag actually uses double letter? this doesn't seem correct" (2026-11-30); "I want the repo name to be wlrp's orthography; I am not wanting 'English' phonemic imports." (2026-11-30); "imported words need to fit the language, not break it. the era orthography has pronunciation rules that can be checkedcheck algonquian-library and snea-* sibling repos" (2026-11-30); "this meets the bar" (2026-11-30) — approving the checked `up-peeplum` derivation and the one coordinated change.

## 2. Not Included

- Historical store records and filed issue/PR bodies that name `up-beeblum` — they are records of their filing time; GitHub URL redirects cover the rename; new surfaces use the current name.
- The corpus store and sibling repos — no upstream names change.
- Any behavior change beyond the rename (modules' logic untouched; the suite proves the rename green).

## 3. Requirements

- **R-1:** The GitHub repository SHALL be renamed to `up-peeplum` (org unchanged; old URLs redirect).
- **R-2:** The Python package SHALL be renamed `src/up_beeblum` → `src/up_peeblum`; `pyproject.toml`'s project name SHALL become `up-peeplum`; every import, docstring reference, prog name, generator-path constant, and test import SHALL follow; `uv.lock` SHALL be regenerated; the suite SHALL run green on the renamed tree.
- **R-3:** Every tracked NAME occurrence SHALL update — README (title, intro title form, Status line), AGENTS.md (title + store-qualifier example), ROADMAP.md (title + `up-beeblum#1`/`#3` qualified refs), the fixture README header, pyproject's comment line, and `.gitignore`'s comment line — with zero old-form NAME occurrences left on those surfaces. **Data-content provenance markers are not name occurrences:** the produce-by references inside `data/derivations/*` (form-map.tsv, components.tsv) are historical filing-time records (like merged PR bodies) and are not renamed; GitHub redirects cover them.
- **R-4:** README's derivation note SHALL be replaced by the checked 2026-11-30 record: the phone chain (up- /əp/; B-i-b-l-u-m → p·iː·p·l·ə·m), its anchors (the card's `p | /p/ ~ /b/` row; the era vowel table's long-i row; the *Mâseepee* precedent; the `-baug`→`-pâq` writing-systems row; Fermino's prefix rules), and the flagged state (no direct attestation of the loan's pronunciation; the reading is the rules' best-effort).
- **R-5:** The local checkout directory SHALL be renamed to `up-peeplum` and the session/store state SHALL update to the new root (the store syncs under the new qualifier; session-init re-run).

## 4. Success criteria

| ID | Criterion | Class | Instrument |
|------|-----------|-------|------------|
| SC-1 | The renamed tree builds green from a fresh clone | behavioral | clone to temp; `uv sync && uv run pytest test/` exit 0; import `up_peeblum` succeeds |
| SC-2 | Zero old-name occurrences on the tracked name surfaces; data-content provenance markers excluded | structural | `grep -rIn "up-beeblum\|up_beeblum\|Up-Beeblum"` over README/AGENTS/ROADMAP/pyproject/src/test/fixtures/.gitignore → zero hits; the data/derivations provenance markers are confirmed still present (they stay) |
| SC-3 | The GitHub repo carries the new name | structural | `gh repo view` name field = `up-peeplum` |
| SC-4 | README's derivation record carries the checked chain + anchors + flag | structural | read README §Provenance; assert chain, anchors, flagged state present |
| SC-5 | The local root is renamed and the store syncs | structural | path-existence of the renamed dir; `local-issues sync` exits clean under the new qualifier |

## 5. Dependencies

| Reference | Relationship | Status |
|-----------|--------------|--------|
| The checked derivation record (2026-11-30, this session) | the name's content of record | satisfied |
| snea-phonetics source-#1 card (vowel table, consonant p-row) | the era-rule anchor set | satisfied (read, 2026-11-30) |
| The writing-systems table + *Kun8seeh*/*Mâseepee* live evidence | the digraph + letter-rule anchors | satisfied |
| Trunk 97c0438 (PRs #14/#15 merged) | the tree the rename lands on | satisfied |
| Local-issues store | syncs under the renamed root | pending |

## 6. Traceability

| Requirement | Success criteria |
|-------------|------------------|
| R-1 | SC-3 |
| R-2 | SC-1, SC-2 |
| R-3 | SC-2 |
| R-4 | SC-4 |
| R-5 | SC-5 |

Every SC traces to a requirement (SC-1→R-2, SC-2→R-2/R-3, SC-3→R-1, SC-4→R-4, SC-5→R-5); no orphans in either direction.

## 7. Documentation Sources

| Source | Type | Location | Verification |
|--------|------|----------|--------------|
| The checked derivation (2026-11-30) | session record | this session's chat (the phone chain + anchors, developer-approved: "this meets the bar") | live greps against the source card, 2026-11-30 |
| snea-phonetics source-#1 card | research card | docs/research/wampanoag-trumbull-1903.md (vowel table lines 99–110; p-row line 131; Brinton §580) | grep, 2026-11-30 |
| Writing-systems table + loan evidence | reference | /tmp/opencode/mws.txt capture + the live wlrp.org/kun8seeh.com fetches | fetched + grepped, 2026-11-30 |
| Trunk state | repository | Brothertown-Language/up-beeblum @ 97c0438 | read, 2026-11-30 |
| Fermino 2000 (Baird) — prefix rules (wu- → u- before m/p/k/w-initial stems; *umahkus*, *up8numun*; possessive up-/əp/ precedents) | reference PDF | snea-phonetics docs/research/reference-pdfs/ (feature/thesis-reference-pdfs) | extracted + verified in the Hicks/Fermino session, 2026-11-24 (pp. 16, 20, 43–58); R-4 and the KDD ground the prefix step in these rules |
| bl-inflectional-standard.yaml:11069 — the *wə- prefix's labial rule, reading_basis goddard-1981 | analysis data | snea-phonetics docs/research/data/bl-inflectional-standard.yaml | read, 2026-11-30 (the in-tree corroboration of the same rule) |

## 8. Cost Frame

Each instrument costs a grep/read/run at cycle time (seconds to minutes); skipping costs the rename shipping half-landed — a repo whose name, package, and references disagree is the drift this spec exists to close, and the fresh-clone run is what proves the renamed tree still builds.

## 9. Edge Cases

- **GitHub rename redirects** — Condition: the old repo URL is referenced in merged PR/issue bodies. Expected behavior: GH redirects old→new; records stay as filed. Resolution: no record rewrites; SC-3 checks the live name.
- **The qualifier follows the directory** — Condition: the local-issues qualifier derives from the checkout directory name. Expected behavior: after the dir rename, mutations use `up-peeplum#N`; the store's github_url fields carry redirected URLs. Resolution: SC-5's sync proves it.
- **Fixture mirror content** — Condition: the fixture corpus-slice README header carries a ticket reference (up-beeblum#4). Expected behavior: updated in place to up-peeplum#4 (the fixture is this repo's tracked file). Resolution: covered by R-3/SC-2.
- **Provenance markers vs the name sweep** — Condition: data-content headers carry "up-beeblum#5" as produce-by records. Expected behavior: they stay as filed (historical records); the name sweep excludes them, so the byte-equality test (#5's suite) is exercised by no rename change and every R-1..R-5 surface completes without data regeneration. Resolution: R-3's narrowed scope + SC-2's exclusion instrument; the test's own value question routes to its owning ticket (#5), not this rename.

## 10. Completion gate

Every success criterion passes before the rename deliverable is complete; partial implementation is not permitted.

*Co-authored with AI: OpenCode (huggingface/zai-org/GLM-5.3-Flash)*
