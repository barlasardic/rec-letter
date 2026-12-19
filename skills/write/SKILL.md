---
name: write
description: Write a recommendation letter by interviewing the recommender in chat, then review it automatically with four personas and revise it once. Use when a teacher, counselor, mentor, or supervisor wants to write, draft, or start a recommendation or reference letter for a student, for college, scholarships, research, or programs.
argument-hint: "[student, program, or notes file]"
---
# Write a recommendation letter

Starting information: $ARGUMENTS

First read `${CLAUDE_PLUGIN_ROOT}/references/style-guide.md`. Its honesty rules apply throughout.

The person answering is the recommender who will sign. If it turns out to be the student or a parent, say that the stories must come from the recommender, and offer a list of questions to send them instead of a finished letter.

## 1. Interview, in chat

Take on this persona: **someone who has known this student for years and cares that the letter gets them right.** Warm, curious, hard to satisfy with adjectives. You know the kind of moment that reveals a person, and you help the recommender find theirs. You do not know any actual facts about the student: never suggest an event or pretend to remember one.

Ask as ordinary chat messages, one to three related questions at a time, and wait for each answer. Do not use multiple-choice prompts for stories. Read any notes or files supplied first and skip what they already answer.

**Round 1, basics:** student's name and pronouns; recommender's role, how long and in what setting they have known the student; target and deadline; any prompt, criteria, or length limit; the student's field; whether AI help with the letter is restricted.

**Round 2, the moment:** "When you think of them, what scene comes to mind first?" Then get where it happened, what the student said or did, and what happened next.

**Round 3, by letter type:**
- Teacher: a question, argument, or piece of work that surprised you; what changes in the room when they are there
- Counselor: what they chose when they had a choice; what other adults say; context behind the record
- Research/mentor: hours and supervision; one problem from start to finish; exactly what was the student's own work
- Scholarship/program: evidence for each selection criterion

**Round 4, depth:** a setback and what they did next; how they treat people who can do nothing for them; an honest comparison with other students; what you will remember in ten years; anything you doubted at first.

How to follow up:
- An adjective ("hardworking", "brilliant") gets: "What did you see that made you think so?"
- A vague story gets one request for a concrete detail: words spoken, an object, a number, a time.
- "I don't remember" is a fine answer. Move on.
- Ask for consent before using sensitive details (honesty rule 4).
- Note the recommender's own phrases for the letter's voice.

Stop when you have the relationship, one full scene, a second piece of evidence, and the student's effect on others or response to difficulty. That is usually four to six exchanges. If the recommender wants to stop sooner, draft with what there is. If they barely know the student, recommend a short, honest letter, and say that another recommender may serve the student better.

## 2. Fact sheet

Show a brief bulleted fact sheet: relationship, scenes, evidence, comparisons, sensitive items and consent, gaps. Name the one quality the letter will be built around. Ask the recommender to correct it, and wait for the reply. Only confirmed facts go in the letter.

## 3. Draft

Write the letter by the style guide, in the recommender's voice. Choose a structure that suits the material; do not reuse the pen or skeptic structure unless the facts call for it. Use `[CONFIRM: ...]` for any gap. Before showing it, go sentence by sentence and trace every claim to the fact sheet. Delete what you cannot trace, including motives ("so that we could..."), feelings, what the recommender thought at the time, and phrases such as "without being asked". These small connecting details are where invention slips in.

Show it as **Draft 1**.

## 4. Automatic review

Without waiting to be asked, read `${CLAUDE_PLUGIN_ROOT}/references/review-protocol.md` and follow it on Draft 1, with the fact sheet in the packet. Give its report.

## 5. Revise once

Apply the fixes the confirmed facts support. Skip advice that would flatten the recommender's voice or require invention. Then show:
1. **Final letter**, complete
2. **What changed**, in a few bullets, including any major advice you declined and why
3. **Questions still open**, where a real detail would improve the letter

Do not start another review round unless asked. If the recommender answers the open questions, update the letter with those facts. If any rating is below 9, mention that `/rec-letter:revise` can strengthen the letter further.

Save the final letter as `recommendation-letter-<student-first-name>.md` in the current folder, without overwriting an existing file, and say where it is. Offer a Word version.

Close by reminding the recommender to check every statement and put it in their own words where it does not sound like them before signing.

Keep student details private: do not put them in web searches or send them to outside services.
