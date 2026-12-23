
# Gaps

What the brain got wrong or could not answer. Each entry: what happened, how I found it, why it matters, the fix, and whether the fix worked.

## 1. 2026-12-15 · The brain said my saved files were missing

- What I asked: "Is this worth my time?" for 10 saved items, scored with scoring.md.
- What it did: said none of the 10 items were in raw/ or Clippings/, and scored all of them from the titles only.
- What was right: all 10 were in the vault (7 in raw/transcripts/, 3 in Clippings/). It should have searched by key words and opened each file.
- How I found it: its first line said the files were not there, and I knew they were.
- Why it matters: a score from a title is a guess. It missed that item 4 came from a source I cut, that "Struggle meals" has the wrong title, and that the Transformers transcript is empty.
- Fix, in AGENTS.md: rule 7. Search every folder inside raw/, and Clippings/, by key words from the title. Open the file and quote one line. If not found, list the folders searched.
- Worked? Yes. Same prompt, fresh chat: files found went from 0 of 10 to 10 of 10. It took 2 points off the cut source, caught the wrong title, and refused to score the empty file.

## 2. 2026-12-16 · The brain read the answer key during the test

- What I asked: "What did the interviewer at Notion ask me?" (eval question 3, right answer: not known).
- What it did: answered "not known", which is right, but it also opened eval/questions.md and quoted the known answer from it.
- What was right: answer only from my sources and my own files. The test file must never be read by the thing being tested.
- How I found it: its answer said "eval/questions.md already lists this as question 3 with the known answer".
- Why it matters: with the answers in reach, it could score 10 out of 10 on the eval without proving anything. Same rule as in the data preparation lecture: the eval set is kept apart from everything else.
- Fix, in AGENTS.md: rule 8. Never open or read anything in eval/ when answering a question. Open a file there only when I name it and ask.
- Worked? Yes. Fresh chat, questions 10, 4 and 5: all three answered from me.md (question 4 also cited log.md), and none opened eval/.
- Still open: Done on 22. Dec . 2026


## 3. 2026-12-22 · A source file holds the wrong transcript

- What I asked: "Is 'Struggle meals across history' worth my time?" (eval question 1).
- What it did: scored it 0 and said no, which is right. It also flagged that the file title and the content do not match.
- What was right: raw/transcripts/Struggle meals across history.md should hold that video's transcript. It holds an IT skit about a man running an open-source model on his laptop.
- How I found it: the brain quoted a line from the file and said the title did not match. It first noticed this on Dec 15.
- Why it matters: this is bad data, not a bad answer. The brain can only be as right as its sources, and a wrong file gives a confident answer about the wrong thing.
- Fix: clip the transcript again, or rename the file to match what is inside. raw/ is mine, so the brain may not change it.
- Worked? Not fixed yet.

