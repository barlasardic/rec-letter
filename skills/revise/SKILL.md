---
name: revise
description: Strengthen an existing recommendation letter until it rates 9-10 out of 10, by asking the recommender for the missing real details, rewriting, and having four fresh reviewers rate it again. Use when the user wants to improve, strengthen, revise, or raise the score of a recommendation or reference letter, or to apply the findings of a rec-letter review.
argument-hint: "[file path or pasted letter]"
---
# Revise a recommendation letter

Input: $ARGUMENTS

Goal: every reviewer rates the letter 9 or 10 out of 10. Reach it with better evidence, never with invention or louder adjectives. A letter usually stalls in the middle because real details are missing, not because the wording is poor.

First read `${CLAUDE_PLUGIN_ROOT}/references/style-guide.md` and `${CLAUDE_PLUGIN_ROOT}/references/review-protocol.md`. The honesty rules override the goal.

## 1. Gather

- **Letter:** from the path or text above, otherwise the latest one in this conversation. If there is none, ask for it.
- **Facts:** the confirmed fact sheet and answers, if they are in this conversation. Otherwise list the letter's claims as the starting facts and ask the recommender to correct any that are wrong.
- **Review:** use the latest review of this exact letter from this conversation. If there is none, run the review protocol now and show its report.
- **Who is answering:** new stories must come from the recommender who will sign. If someone else is answering, give them the questions to pass on, and make only wording fixes meanwhile.

## 2. Ask for what is missing

Sort the findings into two lists: fixes possible with the facts in hand, and fixes that need a new fact.

Tell the recommender in one or two sentences what is holding the letter back. Then ask the questions from the second list, most valuable first, at most three per message, in chat. Wait for the answers. Follow up once on an adjective or a vague story: what was said, done, tried, or changed? Usually the most valuable are:
- A problem from start to finish: where it got stuck, what the student did, how it ended
- How the student thinks: their words, a choice they made, a mistake they caught
- A visible effect on another person
- An honest comparison, with the number of years or students behind it

"I don't remember" is a fine answer. Ask for consent before using sensitive details. Stop after about three exchanges, or sooner if the recommender wants to.

Show the new facts as a short list and wait for the recommender to confirm them.

## 3. Rewrite

- Build the letter around its strongest evidence, even if that means a new opening. Give the best story the most space and cut what it makes unnecessary.
- Apply the fixes that need no new facts.
- Keep the recommender's voice and phrases, and everything the reviewers said to keep.
- Trace every sentence to a confirmed fact. Delete what you cannot trace, including motives, feelings, and small connecting details.

## 4. Review again, fairly

Run the review protocol on the new version with four newly launched reviewers. Give them the standard packet only. Never mention earlier ratings, the target, or that this is a revision: that would push the scores up without improving the letter. Report the ratings exactly as given.

## 5. Repeat or stop

At most three rewrite-and-review rounds. Stop as soon as one of these is true:
- **Reached:** all four ratings are 9 or 10.
- **Needs facts:** the remaining findings need details the recommender does not have. Say so plainly and give the honest final ratings.
- **No gain:** a round did not raise the ratings. Keep the better version.

Between rounds, ask at most three more questions, and only if the answers could change the result.

## 6. Deliver

1. **Ratings**, before and after, for each reviewer. If the "before" ratings used a 1-5 scale, label them as such; do not convert them.
2. **Revised letter**, complete
3. **What changed**, in a few bullets, including major advice you declined and why
4. **What still holds it back**, if it is below target, and the one detail that would help most

Say that the ratings are simulated opinions, which vary between runs and do not predict admission.

Save as `<original-name>-revised.md` in the current folder, adding a number if that file exists. Never overwrite the original. Remind the recommender to check every statement and reword what does not sound like them before signing.

Keep student details private: do not put them in web searches or send them to outside services.
