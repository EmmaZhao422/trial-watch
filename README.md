# Trial Watch · Competitor Clinical Trial Intelligence Agent (Alpha)

Live site: https://emmazhao422.github.io/trial-watch/

A portfolio project by Emma Zhao (Duke University). Pharma competitive-intelligence teams track changes in competitors' clinical trials (status, enrollment, dates, endpoints). Spotting a change is easy; explaining *why* it happened and what it means still takes manual digging. Trial Watch pairs a watchlist (refreshed daily until 14 Dec 2026, now paused) with an AI Agent that investigates each change in public sources and writes a four-part brief: **What happened / What sources say / What is still unclear / Analyst view**. Every fact is linked, inferences are labeled, and "Evidence insufficient" is an accepted answer.

## Status (alpha)

- Watchlist of 13 trials in obesity and related conditions (Lilly, Novo Nordisk, Amgen, AstraZeneca, Pfizer, Verdiva Bio, Aardvark), refreshed roughly daily from the ClinicalTrials.gov API by GitHub Actions from 6 Nov to 14 Dec 2026, with a saved snapshot per run. **The daily refresh was paused on 14 Dec 2026** (the owner is focusing on other projects); the site shows data as of the last run.
- Change detection is automated: a SQL query over every registered version of each trial lists the changes shown on the site.
- 12 briefs so far under instruction v0: 3 runs with ChatGPT on development cases #2 and #3, and runs with Claude on #1 and #4 to #12, plus re-checks of #2 and #3. 7 briefs found a public explanation; 5 report "Evidence insufficient". Changes #7 to #12 were chosen because their kind of change is usually explained in public, so this is not a success rate.
- Brief #2 (run 1) has been reviewed claim by claim: 8 of 8 claims match their sources (5 checked by Emma, 3 by AI). The other briefs are **not yet human-verified**; more human review and an improved instruction (v1) are next. No overall accuracy figure is claimed.

## Files

| File | Purpose |
|---|---|
| `index.html` | The website (one page that reads the data files below) |
| `briefs.json` | Agent-generated briefs (text kept exactly as generated) |
| `watchlist_config.json` | Which trials to track. Add or remove trials here only |
| `watchlist.json` | Latest trial data shown on the site (written by the daily job) |
| `snapshots/` | One snapshot per day; input for SQL-based change detection later |
| `history/versions.csv` | Every registered version of every watchlist trial (one row per trial per version), rebuilt daily from ClinicalTrials.gov Record History |
| `fetch_history.py` | Builds `history/versions.csv` |
| `sql/detect_changes.sql` | Change-detection query over the `versions` table: lists every tracked field that differs from the previous version |
| `run_change_detection.py` | Loads the CSV into SQLite, runs the query, writes `changes.json` (shown on the site as "Detected changes") and `feed.xml` (an Atom feed of the same changes) |
| `agent/instruction_v0.txt` | The Agent instruction (v0), kept under version control; the site pairs it with a detected change to build the Agent input |
| `update_watchlist.py` | Pulls data from the ClinicalTrials.gov API (Python standard library only) |
| `.github/workflows/update-and-deploy.yml` | Site deploy on every push. The data refresh steps run only when the workflow is started by hand (the daily schedule was removed on 14 Dec 2026) |

## How to update

- **Mark a brief as verified:** in `briefs.json`, change that change's `"verification"` from `"unverified"` to `"verified"` after checking every claim.
- **Change the watchlist:** edit `watchlist_config.json`; the next run picks it up.
- **Refresh now:** Actions → "Update watchlist and deploy" → Run workflow.

## Rules for editing

- Do not rewrite, polish or add to the Agent's text in `briefs.json`.
- Do not describe features or results that do not exist yet (e.g. an accuracy rate, or one-click Agent runs).
- No API keys, passwords or personal contact details in this repository.

## Credits

Research design, case selection and fact-checking: Emma Zhao. Instruction v0, watchlist candidates, the change-detection SQL and site code were drafted with AI assistance (Claude / ChatGPT). Agent runs use ChatGPT or Claude with web search. ClinicalTrials.gov records are the source of truth for all trial information.
