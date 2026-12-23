# FDE_pocket

A second brain for someone preparing for a Forward Deployed Engineer job. Built in Obsidian, run with Claude Code through the Claudian plugin. Started from the 100x my-brain layout, every file written by hand.

## Who it is for

An FDE job applicant. Tested on one user so far: me.

## The problem

My learning material was scattered everywhere: job posts, videos, course notes, clippings. None of it was lined up behind one goal, so I could not tell what to learn first or what to skip.

## What I built

A knowledge base with two jobs.

1. Gatekeeper. Every new item (a video transcript, an article) is scored 0 to 10 against my one goal, using the rubric in `scoring.md`. 3 or less is cut and not saved.
2. Answerer. It answers questions from my own files, names the file it used, and says "not known" when the answer is not there.

## How it works

1. Claude Code starts in the vault and reads the rules in `AGENTS.md`.
2. It reads `index.md` to see which page may hold the answer.
3. It opens only that page, for example `me.md`.
4. It answers and names the file. If nothing is there, it says "not known" and the gap is logged in `gaps.md`.

A gap is a bug to be fixed.

## What each part does

| Path | What it does | Who writes it | When the brain reads it |
|---|---|---|---|
| `CLAUDE.md` | One line that tells Claude Code to load the rules | Me | Every time, automatically |
| `AGENTS.md` | The 8 rules, the common jobs, and the folder map | Me | Every time, through `CLAUDE.md` |
| `me.md` | My North Star, strengths, weaknesses, sources, and how I like answers | Me only | Every time, first |
| `now.md` | What I am working on this week and the one job for the brain | Me | Every time, first |
| `index.md` | One line per wiki page, so the brain opens only what it needs | The brain | Every time, first |
| `scoring.md` | Points for and against an item, and the bands: take in, save, cut | Me only | When I ask "is this worth my time?" |
| `progress.md` | My level on each FDE skill, 0 to 3, re-scored on Saturdays | Me only | When I ask about my skills or what to learn |
| `log.md` | One dated line per change, newest first | Whoever made the change | When I ask what changed |
| `gaps.md` | Each miss: what the brain did, what was right, the fix, and whether the fix worked | The brain, after I approve | When I plan what to fix or learn next |
| `raw/` | Sources kept as they came: job posts, transcripts, 100x material, profile, docs | Me | Only when a question needs a source |
| `Clippings/` | Pages saved by the Web Clipper | The clipper | Only when a question needs a source |
| `resources/` | Images and supporting files. New attachments land here | Me | Only when a question needs them. It never changes them |
| `wiki/` | Short pages built from my sources, every line ending with its source file | The brain | When `index.md` points to a page |
| `notes/` | My own notes and my build journey | Me only | Only when a question needs them |
| `eval/` | Test questions with known answers, and the results of each run | Me | Never during normal use. Only when I run a test |
| `README.md` | This map of the project | Me | Not needed. It is for people |
| `OPT.md` | The whole project in one document: operating model, process, tasks and plan | Me | Not needed. It is for people and other LLM tools |

## How I evaluated it

An LLM sounds just as sure when it is wrong as when it is right, so I test it against answers I already know.

- 10 questions, with the answer key written before testing.
- Baseline: plain Claude with no vault (incognito chat, web search and Google Drive on). Run Dec 22.
- Brain: Claude Code with the vault. Run Dec 18.

| | Right out of 10 |
|---|---|
| Plain Claude, no vault | 2 |
| FDE_pocket | 10 |

Honest notes on that number:

- The 2 the baseline got right are trap questions where the correct answer is "not known".
- On one question the baseline gave a confident wrong date taken from an old file. The brain got it right from `me.md`.
- 10 questions is a small sample.

## Two failures I found and fixed

| Failure | Cause | Fix | Retest |
|---|---|---|---|
| Reported saved files as missing | Searched by exact title | Rule 7: search every folder by key words, quote one line | 0 of 10 found, then 10 of 10 |
| Read the answer key during the test | `eval/` was open to it | Rule 8: never open `eval/` unless I name the file | Passed without opening `eval/` |

## Roadmap

### Version 1 (done, Dec 2026)
- Scores any new item 0 to 10 against my goal, and cuts it at 3 or less
- Answers questions from my own files
- Names the file it used
- Says "not known" when the answer is not there
- Logs every miss in `gaps.md`
- Keeps my own notes separate: the LLM writes `wiki/`, only I write `notes/`
- Tested with a 10-question exam: 10 of 10, against 2 of 10 for plain Claude

### Version 2 (next, kept small)
- Exam grows from 10 questions to 20
- A tool that takes in a new source in one step (first Python code in the vault)

### Version 3 (after that)
- Runs as an MCP server in Docker on a cloud host
- I can ask it from the Claude app, on my phone too

### Version 4 (later)
- Exam grows in steps: 30 questions, then 40, then 50
- More sources added at each step
- Interview question and answer pages in `wiki/`
- Interview practice
- Working through business problems

Written 2026-12-15. Updated 2026-12-22.
