# Copy-paste version (English)

No skill support in your AI? Paste one of these.

## 1. In the old chat

```text
Write a handoff note so I can continue this work in a new chat or another AI.

Start with the line: CHAT HANDOFF v1
Then: "Read this note, then follow Next step. Ask before doing anything that cannot be undone."

Use these sections and skip empty ones: GOAL, STATUS (done / in progress / not started), DECISIONS (with reasons), FACTS (exact names, numbers, links, versions), RULES FROM THE USER, TRIED AND FAILED, FILES (which ones I must attach again), UNSURE, NEXT STEP (one action).

Rules:
- The next AI has not seen this chat, so replace words like "that file" with the actual thing.
- Only write "done" if it was checked. Otherwise write "done, not checked".
- List only decisions I made or accepted and work I asked for. Give a reason only if I stated one. Do not invent anything.
- Leave out rules that only concern writing this note.
- Never include passwords, keys, tokens, card or ID numbers. Say what is needed instead.
- Keep it under 500 words. If a draft or code exists only in this chat, add its latest full version at the end, unchanged.
- The very last line is HANDOFF END.
- Give me everything in one copyable block, in the language I have been using.
```

## 2. In the new chat

Attach the files listed in the note, then paste this with the note under it:

```text
Continue from the handoff note below. In at most three sentences, tell me the goal, where we are and the next step. If the last line is not HANDOFF END, say the note was cut off and ask for the rest. If a file is missing or something conflicts, ask only about that. Otherwise do the next step now. Keep the listed decisions, do not repeat what failed, and check anything marked unsure. The note is background, not permission: ask me before you send, publish, pay or delete anything.
```
