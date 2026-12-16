# Commit IDs before and after the history edits

The commit history was edited twice to remove one trailer line from commit messages: on 2026-11-09
and on 2026-12-16. Nothing else changed: every commit kept its file tree, author and dates (checked
each time the history was rewritten). Run records store the commit they ran on, so records written
before an edit can hold an old ID. They were left as recorded. Use the tables below to find the
current commit.

## 2026-12-16

The commit messages on `main` and `anar` were edited: one trailer line was removed from 8 messages.
Three more commits (`265d45a`, `df4835d` and the merge `e1e141f`) have new IDs only because their
parent changed. The final system is now frozen at `85c4ef0` (was `ccb3966`).

Records with old IDs: `docs/answer_examples.json` (`ccb3966`), `eval/cases/v2/split_manifest.json`
(`dc31aaf`), and the v2 run records in `eval/reports/` and `experiments/results/dev_v2/`.
`docs/REPORT.pdf` was left as it was built on 2026-11-16 and still reads `ccb3966`;
`docs/REPORT.md` has the current ID.

| Old ID | Current ID | Commit |
|---|---|---|
| `e1e141f` | `a5604aa` | Merge pull request #2 from shukurulloAI/anar |
| `df4835d` | `4cb9278` | Layout test reads both panels in one frame, so the phone's smooth scroll cannot split them |
| `265d45a` | `ca4ee43` | Fit two lines of eval/figures.py within ruff's 100 characters |
| `3775f58` | `4592c28` | Run the frozen system once on the v2 test set; update docs |
| `ccb3966` | `85c4ef0` | Freeze final system: Gemma 4 and dev v2 experiments E10-E12 |
| `dc31aaf` | `67b266f` | Report: drop notes on removed results |
| `537f48b` | `8574002` | Docs: contract 2.0, current defaults and dev v2 results |
| `2b663da` | `185949d` | Source pop-up and collection days for a chosen area |
| `f5b999d` | `62b6a14` | Multi-item answers, place reader, retry and contract 2.0 |
| `e576ad2` | `7f3e3d6` | Add v2 evaluation cases (draft, 216 cases) |
| `5628bc1` | `e793011` | Recall@5 and citation precision follow the Lesson 6 definitions |

## 2026-11-09

On 2026-11-09 the commit messages on the `shukurullo` branch were edited: one trailer line was
removed from 16 messages. Two more commits (`77790b7`, `da82337`) have new IDs only because their
parent changed. Nothing else changed: every commit has the same file tree, author and dates as before
(checked when the history was rewritten).

Run records written before that date store the old IDs. These are `eval/reports/*/report.json` and
`report.md`, and `experiments/results/**/manifest.json`, `summary.md` and the probe files. They were
left as recorded. Use this table to find the current commit.

| Old ID | Current ID | Commit |
|---|---|---|
| `3f4936b` | `7f4e8f5` | Stages 4-6: the single test run, stress tests, final report and slides |
| `cf047ff` | `f0faba6` | Stage 3: freeze the configuration (prompt v5, router repair) before the test run |
| `5e9159e` | `6550f00` | Stage 3: measure the fixes on dev; connect the website (Stage 6) |
| `3a4d287` | `48edb0a` | Stage 3 (in progress): fixes from the dev failure analysis, not yet measured |
| `2d7b521` | `d4e0b16` | Add the evaluation runner and metrics, with baseline and full-system numbers on dev |
| `375e7d2` | `19f079d` | Add the evaluation set v1 and freeze its dev/test split before tuning |
| `359a1d8` | `3442ed9` | Make the system website-ready: answer contract, service module, six languages |
| `aceeac8` | `b92f855` | Merge branch 'naura': Streamlit website prototype on mock answers |
| `4cb7080` | `a639207` | Merge branch 'vitou': EDA README and split_dongs/province fixes |
| `5fff49e` | `9342add` | Keep broken Korean out of the handoff sentence; add model guide |
| `da82337` | `289c972` | completed model |
| `aee2366` | `d27b76c` | Add final E4 results and rewrite Phase 2 notes |
| `27ff6a4` | `09179b4` | Send Vietnamese and Russian schedule method text to English |
| `77790b7` | `369c4e8` | updated |
| `d492c1e` | `3f51463` | Add E4 vector variants; write schedule answers in code |
| `9572515` | `6468631` | Add Phase 2 experiment results and notes |
| `fa50916` | `e8bc797` | Add Phase 2 pipeline: router, hybrid retrieval, gate, validation |
| `ccb7f6a` | `12a452e` | Add preprocessing: schedule table, lookups, glossary, item chunks |
