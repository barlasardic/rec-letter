---
name: review
description: Review an existing recommendation letter with four independent personas (school counselor, admissions officer, writing expert, topic specialist) and merge their findings. Use when the user wants feedback on, a critique of, or a rating for a recommendation or reference letter for college, scholarships, research, or programs.
argument-hint: "[file path or pasted letter]"
---
# Review a recommendation letter

Input: $ARGUMENTS

1. Get the letter: from the path or text above, otherwise from the conversation. If there is none, ask for it. Read PDF or DOCX files by extracting their text. If several files could be the letter, ask which.
2. Read `${CLAUDE_PLUGIN_ROOT}/references/style-guide.md` and `${CLAUDE_PLUGIN_ROOT}/references/review-protocol.md`.
3. Work out the letter type, recommender's role, target, and field from the letter itself. Ask one short question only if the type or target is unclear and would change the review; otherwise state your assumption and go on.
4. Follow the review protocol and give its report in chat.
5. Do not edit the user's file. End by offering `/rec-letter:revise`, which asks for the missing details, rewrites the letter, and has it rated again.

Keep student details private: do not put them in web searches or send them to outside services.
