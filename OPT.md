# OPT: FDE_pocket

The whole FDE_pocket project in one document: what it is, how it works, what is done, and what comes next. It is written so a person or any LLM tool can read it cold.

OPT means Operating model, Process, Task.

| Part | What it answers |
|---|---|
| Operating model | Who is this for, and what does success look like? |
| Process | What repeating workflows deliver that? |
| Task | Which single actions inside those workflows get built or automated, and in what order? |

This is the public copy. Personal details live only in the owner's private `me.md`.

---

## Part 1: Operating model

### 1.1 The one-line description

FDE_pocket is a second brain for someone preparing for a Forward Deployed Engineer (FDE) job. It is a folder of plain markdown files in Obsidian. Claude Code reads the folder through the Claudian plugin and follows a rule file.

### 1.2 Who it is for

| Item | Detail |
|---|---|
| Customer | An FDE job applicant |
| Tested on | One user so far, the builder herself |
| Builder | Faheem Unnisa. About 10 years in software engineering (Android), then marketing and training, now AI engineering. 100xEngineers Cohort 7 |
| Why one customer only | It has been tested on one person. Claims about other users are not made yet |

### 1.3 The problem

- Learning material was scattered everywhere: job posts, videos, course notes, clippings.
- None of it was lined up behind one goal.
- So it was not clear what to learn first or what to skip.
- The real issue was lack of clarity, not too much content.

### 1.4 The goal and what success looks like

| Item | Detail |
|---|---|
| North Star | One checkable sentence in `me.md`: where the owner is now, the goal, the date, and the proof |
| Why this project | It trains the weakest skills, and it is proof that can be shown and explained in interviews |
| Success for the brain | It answers from the owner's own files, names the source, says "not known" when it does not know, and beats plain Claude on a fixed exam |
| Reusable | Change `me.md` and the same brain serves the next goal |

### 1.5 Measured result so far

| Run | Setup | Date | Right out of 10 |
|---|---|---|---|
| Brain | Claude Code with the vault | Dec 18, 2026 | 10 |
| Baseline | Claude incognito chat, all ten questions in one message, web search and Google Drive on, no vault | Dec 22, 2026 | 2 |

Honest notes on that number:

- The 2 the baseline got right are trap questions, where "not known" is the correct answer.
- On one question the baseline gave a confident wrong date taken from an old file. The brain got it right from `me.md`.
- 10 questions is a small sample. The plan is to grow it in steps.

### 1.6 Principles the project follows

| Principle | Meaning |
|---|---|
| Code does fixed work, the LLM does judgment | Fetching, storing and naming are for code. Scoring, teaching and answering are for the LLM |
| Manual first, automate later | Every flow is run by hand before a tool is written for it |
| Sources are never edited | `raw/` and `Clippings/` stay as they came |
| The LLM proposes, the owner approves | The brain never writes in the owner's files |
| Every line names its source | No source, no line |
| A gap is a bug to be fixed | A wrong or missing answer is logged with cause, fix and retest |
| The exam is kept apart | The brain never reads `eval/` |
| Truth first | If a request conflicts with the North Star, the brain says so |
| Personal details live in one place | They sit only in `me.md`. Other files point to it |

---

## Part 2: Process

### 2.1 The two jobs of the brain

| Job | What it does | Rulebook | When it runs |
|---|---|---|---|
| Gatekeeper | Scores any new item 0 to 10 against the goal. 7 or more: take it in. 4 to 6: save the link. 3 or less: cut it | `scoring.md` | Every time a new item comes in |
| Answerer | Answers questions from the owner's own files, names the file, says "not known" when the answer is not there | `AGENTS.md` | Every time a question is asked |

The gatekeeper checks content. The eval checks the brain. They are different things.

### 2.2 The repeating workflows

| # | Workflow | Trigger | Steps | Output | Done by |
|---|---|---|---|---|---|
| 1 | Collect | A useful video, article or job post is found | Clip it with the Obsidian Web Clipper, or save it into `raw/` | A new file in `raw/` or `Clippings/` | Owner, by hand today |
| 2 | Filter | "Is this worth my time?" | Read `me.md`, `now.md`, `scoring.md`. Search `raw/` and `Clippings/` by key words. Open the file, quote one line. Score it | Yes or no in one line, score, band, one reason | Brain |
| 3 | Take in | "Take in raw/[name]" | Read the source. Write a short wiki page, one fact per line, each ending with its source. Add one line to `index.md` and one to `log.md` | A wiki page | Brain, after owner approves |
| 4 | Answer | Any question | Read rules. Read `index.md`. Open only the page needed. Answer and name the file | An answer with its source, or "not known" | Brain |
| 5 | Log a gap | The brain was wrong or could not answer | Write what was asked, what it did, what was right, how it was found, why it matters, the fix, and whether the fix worked | An entry in `gaps.md` | Brain proposes, owner approves |
| 6 | Eval | After any change to the brain, such as a new rule | Ask the fixed questions in fresh chats. Mark each against the answer key written beforehand | Before and After columns in `eval/questions.md` | Owner, by hand |
| 7 | Weekly review | Once a week | Re-score the skills studied that week. Pick the next topic. Update `now.md` and `progress.md` | Next week's focus | Owner |
| 8 | Teach | "What is X?" | Explain at an industry-beginner level first. Go deeper only when asked | A simple explanation | Brain |

### 2.3 How one question is answered, step by step

1. Claude Code starts in the vault folder and loads `CLAUDE.md`, which points to `AGENTS.md`.
2. It reads `me.md`, `now.md` and `index.md` first.
3. It opens only the page that may hold the answer.
4. It answers and names the file. If nothing is there, it says "not known" and the question is logged in `gaps.md`.

### 2.4 The eight rules in AGENTS.md, in short

| # | Rule |
|---|---|
| 1 | Read `me.md`, `now.md` and `index.md` first, every time |
| 2 | Never change anything in `raw/` or `Clippings/` |
| 3 | Never write in `notes/`, `me.md`, `progress.md` or `scoring.md` |
| 4 | Write only in `wiki/`. Every line ends with its source file |
| 5 | Date every write. Do not erase an old line, mark it as replaced |
| 6 | Save only what will still matter next week |
| 7 | Before scoring, search every folder in `raw/` and `Clippings/` by key words, open the file, quote one line. If not found, list the folders searched |
| 8 | Never open `eval/` when answering a question. Only when the owner names the file |

### 2.5 The folder structure

| Path | What it holds | Who writes it | When the brain reads it |
|---|---|---|---|
| `CLAUDE.md` | One line that loads the rules | Owner | Every time, automatically |
| `AGENTS.md` | The 8 rules, the common jobs, the folder map | Owner | Every time |
| `me.md` | North Star, strengths, sources, how answers should look | Owner only | Every time, first |
| `now.md` | This week's focus | Owner | Every time, first |
| `index.md` | One line per wiki page | Brain | Every time, first |
| `scoring.md` | Points for and against an item, and the bands | Owner only | When asked "is this worth my time?" |
| `progress.md` | Skill level on each skill, 0 to 3 | Owner only | When asked about skills |
| `log.md` | One dated entry per change, newest first | Whoever made the change | When asked what changed |
| `gaps.md` | Each miss, with cause, fix and retest | Brain, after approval | When planning fixes |
| `raw/` | Sources as they came: job posts, transcripts, documents, profile | Owner | Only when a question needs a source |
| `Clippings/` | Pages saved by the Web Clipper | The clipper | Only when needed |
| `resources/` | Images and supporting files | Owner | May read, never change |
| `wiki/` | Short pages built from sources | Brain | When `index.md` points to a page |
| `notes/` | The owner's own notes | Owner only | Only when a question needs them |
| `eval/` | The exam questions, answer key and results | Owner | Never during normal use |
| `README.md`, `OPT.md` | The map and the full description of the project | Owner | Not needed. They are for people |

Why markdown: plain text files are easy for a person to read and cheap for an LLM to read.

### 2.6 The tools in use

| Tool | Used for |
|---|---|
| Obsidian | The vault and the editor |
| Claude Code | The LLM that follows the rules |
| Claudian plugin | Runs Claude Code inside Obsidian |
| Obsidian Web Clipper | Saves web pages and transcripts |
| Git and GitHub | Publishing this public skeleton |
| Planned: Python | The ingest tool in version 2 |
| Planned: MCP and Docker | Hosting in version 3 |

---

## Part 3: Tasks

### 3.1 What is done (version 1)

| Date | What happened |
|---|---|
| Dec 4 to 9 | Idea chosen from the 100x "Connecting the Dots of LLM" lecture. North Star, sources and output defined. Job posts saved. Skill map built. Structure locked |
| Dec 10 | Decision to build on the 100x my-brain layout, every file written by hand |
| Dec 11 | Level 1 done. Claude Code and Claudian working. The brain answered from files with sources. First filter test on 10 items |
| Dec 14 | Bug-fix pass: 13 files with a double .md ending renamed, scoring rebuilt to a 13 point scale, links fixed |
| Dec 15 | Failure 1 found and fixed with rule 7 |
| Dec 16 | Exam grown to 10 questions. Failure 2 found and fixed with rule 8 |
| Dec 18 | Brain scored 10 of 10. A stale answer key was found and corrected, with a note on record |
| Dec 22 | Clean baseline run: 2 of 10. README rewritten with a roadmap. `resources/` folder added |
| Dec 23 | Public skeleton created as a separate folder from the private vault |

### 3.2 The two failures found and fixed

| Failure | Cause | Fix | Retest |
|---|---|---|---|
| The brain reported saved files as missing and scored from titles only | It searched by exact title | Rule 7: search every folder by key words, open the file, quote one line | Files found went from 0 of 10 to 10 of 10 |
| The brain read the answer key during the test | `eval/` was open to it | Rule 8: never open `eval/` unless the owner names the file | Fresh chats answered from `me.md` and did not open `eval/` |

A third entry is open: one source file holds the wrong transcript. The brain flagged it. See `gaps.md`.

### 3.3 The roadmap

| Version | Status | What is in it |
|---|---|---|
| 1 | Done, Dec 2026 | Filter. Answers from own files with the source named. "Not known". Gaps logged. `wiki/` for the LLM and `notes/` for the owner. Exam: 10 of 10 against 2 of 10 |
| 2 | Next, kept small | Exam grows from 10 to 20 questions. A tool that takes in a new source in one step, which is the first Python code in the vault |
| 3 | After that | Runs as an MCP server in Docker, so the brain can be asked from the Claude app, on a phone too |
| 4 | Later | Exam grows in steps: 30, then 40, then 50 questions. More sources at each step. Interview question and answer pages in `wiki/`. Interview practice. Working through business problems |

Why this order: version 2 is small so that version 3 comes sooner.

### 3.4 Task list in order

| # | Task | Version | Status |
|---|---|---|---|
| 1 | Public skeleton folder, kept separate from the private vault | 1 | Done |
| 2 | First commit and push to GitHub | 1 | In progress |
| 3 | Three-minute demo, including one failure and its fix | 1 | To do |
| 4 | Ten more exam questions, to reach 20 | 2 | To do |
| 5 | The ingest tool | 2 | To do. Masterplan in Part 4 |
| 6 | MCP server that exposes the vault as read-only tools | 3 | To do |
| 7 | Package it in Docker and run it | 3 | To do |
| 8 | Grow the exam and sources in steps | 4 | Later |
| 9 | Interview pages and interview practice | 4 | Later |

---

## Part 4: Masterplan for the next automation, the ingest tool

This part is a proposal, to be confirmed before building.

### 4.1 Objective and scope

| | |
|---|---|
| Objective | Take in a new source in one step, so adding a transcript or job post is not five manual actions |
| In scope | Save the source into the right folder in `raw/` with a clean file name and date. Refuse an exact duplicate. Add one dated line to `log.md`. Print what it did |
| Out of scope | Scoring the item, writing the wiki page, editing `index.md`. Those are judgment and stay with the brain. Scraping, scheduling and anything that runs on its own |

### 4.2 Example use

- "I clipped a video. I run one command with the file. It lands in `raw/transcripts/` with a clean name, and the log has a line for it."
- "I try to add the same job post twice. The tool tells me it is already there and changes nothing."
- "The file is empty. The tool refuses it and says why."

### 4.3 Steps, inputs and outputs

| Step | Input | Output |
|---|---|---|
| 1. Read the file given | A path to a markdown or text file, and a type: job, transcript or doc | The text |
| 2. Check it | The text | Stop if it is empty or too short |
| 3. Check for a duplicate | The text and the target folder | Stop if the same content already exists |
| 4. Name and save | Title and today's date | A new file in the right `raw/` folder. The original is never changed |
| 5. Log | What was saved and where | One dated line at the top of `log.md` |
| 6. Report | | A short message: saved, skipped, or refused, with the reason |

After this, the owner asks the brain "Is this worth my time?" and, if it scores 7 or more, "Take in raw/[name]".

### 4.4 Integration points

| Connects to | How |
|---|---|
| The vault folder | Reads and writes files on the local disk. No login needed |
| `log.md` | Adds one line at the top |
| Rules in `AGENTS.md` | Must respect rule 2: it adds new files to `raw/`, it never edits existing ones |
| Nothing online | No API keys and no network in the first version |

### 4.5 Success measures and acceptance checks

- One command replaces the manual steps for saving a source.
- A duplicate is refused, with a clear message.
- An empty file is refused.
- No existing file in `raw/` is ever changed.
- Every run leaves one line in `log.md`.
- Errors are caught and explained, the tool does not crash.
- After the tool is added, the exam is run again and the score does not drop.

### 4.6 Implementation checklist

1. Write down the manual steps as they are done today.
2. Decide the file name pattern and the folder for each type.
3. Create `tools/ingest.py` with the read, check and save steps.
4. Add the duplicate check.
5. Add the log line.
6. Add error handling and a short report.
7. Try it on three real sources: one job post, one transcript, one duplicate.
8. Add one row for `tools/` in `AGENTS.md` and the README.
9. Run the exam again.
10. Write one log entry and, if anything failed, one gaps entry.

---

## Part 5: Reference

### 5.1 Decisions made, and why

| Decision | Why |
|---|---|
| Build by hand | First project. Every choice must be explainable |
| Layout started from the 100x my-brain template, and the README says so | The layout is public and recognisable. The rules, eval and fixes are original |
| One customer in the README | Tested on one person only |
| Skill scores live in `progress.md`, job demand lives in `wiki/fde_skill_map.md` | One is the owner's, the other is derived from job posts |
| `wiki/` for the LLM, `notes/` for the owner alone | Keeps the owner's thinking separate from generated text |
| `gaps.md` only for wrong or missing answers. Vault changes go in `log.md` | Keeps the failure record clean |
| Baseline is a Claude incognito chat | A normal chat knows the owner through memory and past chats, so it is not a fair test |
| Two folders: a private vault and a public skeleton | A private file can never reach GitHub by accident, and the private brain can keep growing |
| Docker for hosting | Docker is asked for in job posts and is a skill to build |
| Version 2 kept small, 20 questions | To reach Docker and MCP sooner. The exam grows again in version 4 |
| Interview practice and business problems are in version 4, not described as built | They are wanted but not built |

### 5.2 Private vault and public skeleton

| In the private vault only | In this public skeleton |
|---|---|
| The real `me.md`, `now.md`, `progress.md` | The same three files as fill-in templates |
| `notes/` | An empty `notes/` folder |
| Everything in `raw/` and `Clippings/` | Empty folders with a short note |
| Images in `resources/` | An empty `resources/` folder |
| Obsidian and plugin settings | Not included |
| | `README.md`, `OPT.md`, `AGENTS.md`, `CLAUDE.md`, `scoring.md`, `index.md`, `log.md`, `gaps.md`, `eval/`, `wiki/` |

### 5.3 How to use this skeleton yourself

1. Copy this folder and open it in Obsidian as a vault.
2. Fill in `me.md`, `now.md` and `progress.md`.
3. Edit `scoring.md` so the points match your own goal.
4. Put your sources in `raw/`.
5. Open Claude Code in the folder and ask "Is this worth my time?" about one source.
6. Write your own exam in `eval/questions.md`, with the answers written before you ask.

### 5.4 Assumptions in this document

- The ingest tool design in Part 4 is a proposal, not a decision.
- Version 3 is described as an MCP server with read-only tools. The exact tools have not been designed.
- Version 4 exam sizes of 30, 40 and 50 are planned steps. The dates for them are not set.
