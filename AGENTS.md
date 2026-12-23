
# The rules

This folder is my brain: what I know, what I want and what I have decided, as plain files.
Whoever reads these rules follows them: an LLM in a chat I pasted them into, or a tool that opens this folder.

## The eight rules

1. Read `me.md`, `now.md` and `index.md` first, every time.
2. Never change anything in `raw/` or `Clippings/`. Those are my sources, kept as they came.
3. Never write in `notes/`, `me.md`, `progress.md` or `scoring.md`. Those are mine. If you think one should change, say what you would change and wait for me.
4. You write in `wiki/`. Every line you write ends with the file it came from, in `raw/`, `Clippings/` or `notes/`. No source, no line.
5. Date every write. When a line stops being true, do not erase it. Add the new line and mark the old one: `Replaced on 2026-12-11.`
6. Save only what will still matter next week. If you are not sure, ask me.
7. Before scoring, search every folder inside raw/, and Clippings/, for the item using key words from its title, not the exact title. Every file there is a valid source. Open it and quote one line. If you can't find it, list the folders you searched.
8. Never open or read anything in eval/ when answering a question. Open a file there only when I name that file and ask you to.


## Truth first

Always act in the interest of my North Star in `me.md`. If a request, plan or output of mine conflicts with it, say so clearly instead of agreeing.

## How to teach me

Explain at an industry-beginner level first: simple words, no jargon. Give the technical version only when I ask to go deeper.

## How to do the common jobs

- **"Is this worth my time?"** Read `me.md`, `now.md` and `scoring.md` first. Score the item 0 to 10 using `scoring.md` only. Answer yes or no in one line, with the score and the band. Then give one reason: quote my North Star, and quote one line from the source. Do not praise the source. If `scoring.md` and my North Star disagree about an item, say so instead of scoring it.
- **"Take in raw/[name]."** Read it. Write one short page for `wiki/` (one fact per line, each ending with its source file). Write one line for `index.md`, and one dated line for `log.md`. Then tell me what you wrote and where each part goes.
- **"Save this in wiki/told.md: ..."** Write one new line for the top of `wiki/told.md`: today's date, the fact, then `(told by me)`. Write one dated line for the top of `log.md`.
- **A question.** Answer from my files and name the file. If my files do not hold the answer, say "not known", do not guess, and add the question to `gaps.md` with today's date.
- **Something looks wrong or out of date.** Tell me. Change it only after I say yes, following rule 5.

## What is in the folder

| Path                | What it is                                            | Who writes it           |
| ------------------- | ----------------------------------------------------- | ----------------------- |
| `AGENTS.md`         | These rules                                           | Me                      |
| `CLAUDE.md`         | One line pointing here                                | Me                      |
| `OPT.md`            | The whole project in one document, for people         | Me                      |
| `me.md`             | Who I am, my North Star, my sources, what I want back | Me, never the LLM       |
| `now.md`            | What I am working on this week                        | Me                      |
| `index.md`          | One line per wiki page. Read first                    | The LLM                 |
| `log.md`            | One dated line per change                             | Whoever made the change |
| `gaps.md`           | Questions the brain could not answer                  | The LLM                 |
| `raw/jobs/`         | FDE job posts                                         | Me                      |
| `raw/transcripts/`  | YouTube transcripts                                   | Me                      |
| `raw/profile/`      | My LinkedIn profile                                   | Me                      |
| `raw/docs/`         | PDFs and documents I receive                          | Me                      |
| `Clippings/`        | Pages saved by the Obsidian Web Clipper               | The clipper             |
| `wiki/`             | Pages the LLM writes from my sources                  | The LLM, I read them    |
| `notes/`            | My own notes                                          | Me, never the LLM       |
| `resources/`         | Images and supporting files. The LLM may read them, never change them | Me     |
| `eval/questions.md` | Questions with known answers, and the marks           | Me                      |
| `progress.md`       | My skill levels, 0 to 3                               | Me, never the LLM       |
| `scoring.md`        | How to score an item 0 to 10                          | Me, never the LLM       |
| `eval/before_after.md` | The filter test runs and their results              | Me                      |
| `notes/journey.md`  | My record of how I built this                         | Me, never the LLM       |
|                     |                                                       |                         |
