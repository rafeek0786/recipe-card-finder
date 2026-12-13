# Documentation verification — 13 December 2026

## Scope and preservation

Only README.md and documentation assets under docs/ are changed. Application modules, requirements, account data, recipe data and original background images are unchanged. The comparison baseline is commit `e5403dc064211adeecb58ac509e4afcbc72ffa5f`.

The existing application ran from a disposable working folder with byte-identical app.py, db.py, ai_bot.py and original artwork. No original account file, recipe database or uploads were copied into that folder. A newly registered demonstration account and two explicitly named demo recipes were used. Screenshots contain no password or token. The temporary loopback server was stopped after verification.

## Actual application results

| Check | Result |
| --- | --- |
| Python 3.11 / Streamlit 1.68.0 loopback startup | PASS; health endpoint became ready |
| Signup and login | PASS; newly created demonstration account |
| Recipe creation and gallery | PASS; two records written through the real UI |
| Case-insensitive search | PASS; gallery filtered using actual saved records |
| Ingredient suggestions | PASS; actual rule-based helper, no LLM |
| Stored preparation steps | PASS; returned the saved recipe text |
| Owner edit and deletion | PASS; actual UI operations |
| SQLite persistence after edits | PASS; only Demo - Herbed Pasta remained, owned by the demo account |
| Genuine screenshot capture | PASS; five original-UI captures, including narrow screen |
| Media upload and administrator workflow | NOT TESTED; source-inspected only |
| Fresh environment install / production deployment / full security audit | NOT RUN; no such success claim |
| CI | NOT CONFIGURED; no workflow added in this documentation-only update |

## Reproduction and evidence

The tested invocation was `python -m streamlit run app.py --server.address 127.0.0.1 --server.port 8606 --server.headless true --browser.gatherUsageStats false`, launched in the isolated working folder using an existing compatible environment. The README documents a dedicated environment and safe copy of the application for a new local demo. This dedicated environment was not installed during the audit.

`SOURCE_SNAPSHOT.json` records the inspected code/dependency files using canonical UTF-8 LF text hashes and raw hashes for the original artwork. `SCREENSHOTS.json` records the genuine JPEG checksums. Neither inventory includes account-file contents, credentials or runtime databases.

README checks passed: actual GitHub Markdown API rendering; all local asset links and heading targets; valid UTF-8; safe static SVGs; all five screenshot hashes; seven original source/artwork hashes; existing data-file size/timestamp preservation; and offline PowerShell parsing of all three documented command blocks. Browser previews passed at 1440, 720, 390 and 320 pixel widths, including light mode, with no broken images or page overflow. All five expandable screenshot sections render and keyboard toggling passed. Banner, badge and diagram text remained inside their SVG viewports. Hosted GitHub rendering and remote commit verification are separate publication checks; they are not implied by an application test pass.

## Limitations retained

Original UI contrast, legacy authentication, concurrency limitations, simple matching and media handling remain as described in the README. No application fixes were made. Screenshots demonstrate existing behavior with demonstration content; they are not evidence of a production system, nutritional correctness or generative AI.
