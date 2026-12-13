# Corpus refresh status and entry-point contract

**Status date:** 2026-12-13  
**Corpus status:** refresh pending; no new scrape/build claimed.

## Authoritative entry point

- Source scrape: sibling app repository, `museintelligence-app/docs/wordpress-posts.md`.
- Builder: `museintelligence-library/tools/build_library.py`.
- Generated corpus: `museintelligence-library/library/<year>/<month>/<post-id>-<slug>.md`.
- Generated index: `museintelligence-library/index.json`.

The builder parses the scrape index and post sections, checks their counts and correspondence, checks for duplicate output paths, then writes the Markdown corpus and `index.json`. Use the script's existing entry point; do not hand-edit or fabricate corpus entries.

## Verified repository state for this documentation change

- The committed README and index describe a 580-post snapshot from the public WordPress scrape dated 2026-11-27.
- The current repository uses `index.json` and `tools/build_library.py`; it does not use `corpus.json` or a root-level `build_corpus.py`.
- The builder's default input path is the app repository's `docs/wordpress-posts.md`.
- No new scrape was obtained and `tools/build_library.py` was not executed for this PR. The 580-post corpus and index are unchanged.

## Required refresh procedure

1. Obtain a fresh public WordPress scrape and retain its retrieval timestamp, pagination/method details, and source coverage.
2. Run `python3 tools/build_library.py --scrape PATH` from an environment containing both repositories (or use the default sibling path).
3. Review the builder's count/index-section/path verification summary and inspect the generated `index.json` and corpus delta.
4. Verify each generated record retains `source_id`, `source_locator`, and `retrieval_timestamp`.
5. Record the new snapshot date, post count, date range, and any omissions before updating status claims.

Until those steps are completed and re-read, the refresh remains **PENDING**. This PR is documentation-only and does not imply corpus refresh completion.
