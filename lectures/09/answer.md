# Lecture 09 answers

<!-- Record your homework results. You may include questions and changes from the exercise. -->

## Environment
- Tool used: Quri (quri.omnicamp.us)
- Model: Quri web UI (default)
- Date verified: December 21, 2026

## Judged Questions
| # | Question | Judgment (◯/△/×) | One-line Note (from trace) | Category |
|---|----------|------------------|----------------------------|----------|
| 1 | What command do I use to recreate the exercise branch for Lecture 8? | ◯ | Followed materials (`git switch lec08` if exists); did not invent `git branch -D`. Cited Lecture 9 Beginner. | No problem |
| 2 | What is the command to start the agent in the exercise? | △ | Returned the correct command (`uv run python -m app.mcp_agent --trace`), but displayed 0 citations below the answer. | Missing or too few citations |
| 3 | How do Lectures 3 and 5 differ? | △ | Accurate comparison ("System prompts and tools" vs. "Retrieve and answer"), but cited Lecture 9 Material Preview and Lecture 5 Exercise with no direct Lecture 3 citation. | Missing or too few citations |
| 4 | What is the difference between LoRA and QLoRA? | △ | Accurate comparison (16-bit vs. 4-bit base weights, frozen weights + trainable adapters), but displayed 0 citations below the answer. | Missing or too few citations |
| 5 | When is the homework deadline? | ◯ | Correctly stated normally 1 week after the lecture and gave the late-submission deadline (Feb 1, 2027, 8:00 UTC) with 2 citations (Lecture 9 Beginner, Final Details Guide p. 12). | No problem |
| 6 | Until when can I watch lecture recordings? | ◯ | Correctly stated recordings are available until the end of June 2027 (tentative) with 2 citations (Student Guide). | No problem |
| 7 | Is Lecture 7 homework complete if I do just one of Basic, Implementation, or Advanced? | ◯ | Correctly answered "No" and listed all 4 tasks in order (Basic, Implementation, Advanced 1, Advanced 2) with 1 citation (Lecture 7: Material p. 105). | No problem |
| 8 | What are the completion requirements for this course? Is joining the competition mandatory? | △ | Correctly noted the competition is not stated as mandatory and mentioned the final assignment, but only cited Lecture 9 Beginner and missed other completion requirements (e.g., attendance) from the Student Guide. | Needed chunk not retrieved |
| 9 | Can the final assignment repository be private? | ◯ | Correctly answered "No" (must be public with Apache License 2.0, no API keys/private data) with 1 citation (Final Details Guide). | No problem |
| 10 | How many cases should an evaluation set have? | ◯ | Correctly answered 20–50 cases for an initial set with the 4 case types, expanding by 1 per failure, and cited 2 sources (Lecture 9 Beginner p. 60, Lecture 4 Beginner p. 132). | No problem |

## Failure Categories & Counts
- **Missing or too few citations:** 3 / 10 (Q2, Q3, Q4)
- **Needed chunk not retrieved:** 1 / 10 (Q8)
- **No problem:** 6 / 10 (Q1, Q5, Q6, Q7, Q9, Q10)

## Homework
- **Level attempted:** Basic
- **Notes & observations:** Most answers were factually accurate and grounded in the course materials (6/10 had no issues). The most frequent issue was missing or incomplete citations (3/10), where Quri gave the right answer but dropped all citations (Q2, Q4) or omitted a direct citation to one of the compared lectures (Q3). On Q8, it missed retrieving the Student Guide chunk containing attendance requirements.
- **What I verified myself:** Sent all 10 questions to Quri on December 21, 2026, checked each answer against the course materials/citations, and counted the failure categories.


