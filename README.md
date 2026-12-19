# rec-letter

A [Claude Code](https://claude.com/claude-code) plugin that helps teachers, counselors, and mentors write honest, specific recommendation letters, and reviews letters from four points of view.

| Command | What it does |
|---|---|
| `/rec-letter:write` | Interviews you about the student, drafts the letter, has it reviewed, and revises it once |
| `/rec-letter:review` | Gives an existing letter four independent reviews and one merged report |
| `/rec-letter:revise` | Asks for the missing details, rewrites the letter, and has it rated again, aiming for 9-10 out of 10 |

It covers teacher, counselor, research/mentor, and scholarship or program letters.

## Install

In Claude Code:

```
/plugin marketplace add barlasardic/rec-letter
/plugin install rec-letter@rec-letter
```

Then start a new session.

## Write a letter

```
/rec-letter:write Maya, a student in my chemistry class, applying to a summer research program
```

1. **Interview.** Claude takes the part of someone who cares that the letter gets the student right. It asks a few questions at a time and follows up on adjectives: "What did you see that made you think so?"
2. **Fact sheet.** You correct and confirm the facts. Only confirmed facts go in the letter.
3. **Draft.** Written in your voice, usually one page. Gaps are marked `[CONFIRM: ...]`.
4. **Review.** The four reviewers read the draft automatically.
5. **Revision.** You get the final letter, a list of changes, and any questions still open. The letter is saved in the current folder as `recommendation-letter-<student-first-name>.md`.

The recommender should be the one answering. Students and parents can get a list of questions to pass on to their recommender.

## Review a letter

```
/rec-letter:review letter.pdf
```

You can also paste the letter. Your file is not changed.

| Reviewer | Looks for |
|---|---|
| School counselor | The whole person, context, private details, phrases that could be misread |
| Admissions officer | What is memorable after one read, and whether claims have evidence |
| Writing expert | Opening and ending, real scenes, a believable voice |
| Topic specialist | Accuracy in the student's field, and how impressive the work really is |

Each runs as a separate agent and does not see the others' opinions. The report shows four ratings out of 10, what to keep, what to fix first, where the reviewers disagree, and questions only the recommender can answer.

| Rating | Meaning |
|---|---|
| 1-2 | Hurts the application |
| 3-4 | Generic |
| 5-6 | Solid but forgettable |
| 7-8 | Strong |
| 9-10 | Among the best they would read this year |

## Strengthen a letter

```
/rec-letter:revise letter.md
```

1. It uses the latest review, or runs one first.
2. It asks for the real details the reviewers found missing, a few questions at a time.
3. It rewrites the letter around the strongest evidence.
4. Four fresh reviewers rate the new version. They are not told the earlier ratings or the target.
5. It repeats for up to three rounds, and stops early if the target is reached or only new facts would help.

The target is not guaranteed. If the details are not there, it says so instead of inventing them. The result is saved as a new file; the original is not changed.

## Honesty and privacy

- The plugin is instructed never to invent anecdotes, numbers, quotes, or rankings. AI can still make mistakes, so check every sentence before you sign.
- Sensitive details, such as health or family circumstances, are used only if you confirm the student agrees.
- It is instructed to keep student details out of web searches and outside services. What you type is still processed by Claude, so follow your school's privacy rules.
- Some schools and programs restrict AI help with letters. Their rules come first.
- Ratings are simulated opinions, not predictions of admission.

## Customize

| File | Controls |
|---|---|
| `references/style-guide.md` | What counts as a good letter |
| `references/review-protocol.md` | How reviews are run and reported |
| `agents/` | The four reviewers |
| `skills/write/SKILL.md` | The interview and drafting steps |
| `skills/revise/SKILL.md` | The target rating, questions, and revision rounds |

## Sources

The style guide draws mainly on MIT Admissions' [How to write good letters of recommendation](https://mitadmissions.org/apply/parents-educators/writingrecs/), along with patterns from two letters written for admitted students and general third-party admissions advice. This project is not affiliated with or endorsed by MIT or any other university.

## License

[MIT](LICENSE)
