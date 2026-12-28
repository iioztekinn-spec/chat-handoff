# Chat Handoff

**Move your work from one AI chat to another without starting over.**

[Türkçe](README.tr.md)

Chat too long? Out of messages? Want a second AI to take over? Chat Handoff turns the conversation into one short note. Paste it into a new chat and carry on.

- Plain text: no code, no account, nothing sent anywhere by the skill itself
- Made for any AI chat that accepts text, such as Claude, ChatGPT, Gemini or Copilot
- For any kind of work: writing, study, planning, research, code
- Tells the AI to leave out passwords and keys, and to mark what was never checked

## Use it now, without installing

1. Copy the first prompt from [prompts/en.md](prompts/en.md) into your old chat.
2. Copy the note you get.
3. In the new chat, attach the files it lists, then paste the second prompt with the note.

## Install as a skill

For AI tools that support the `SKILL.md` format, add the folder [`skills/chat-handoff`](skills/chat-handoff) the way your tool describes. Then say:

> Hand off this chat

To continue, paste the note into the new chat.

## Example

```text
CHAT HANDOFF v1
Read this note, then follow "Next step". Ask before doing anything that cannot be undone.

GOAL
A 3-day Rome plan for 2 adults and a 6-year-old, as a one-page list.

STATUS
Done: Day 1 and Day 2 (user approved)
Not started: Day 3

DECISIONS
- No car: the family prefers walking and the metro
- Colosseum on Day 1: the user already has tickets for 10:00

RULES FROM THE USER
- At most 2 sights a day, lunch by 12:30

UNSURE
- Villa Borghese bike rental hours were not checked

NEXT STEP
Plan Day 3 around Villa Borghese, then give the full one-page list.

HANDOFF END
```

## Tested

A shortened Turkish version of the first prompt was run once in Gemini (28 December 2026). The goal, status, facts and next step were right. It also listed a task nobody asked for and guessed some reasons, and the note we received was cut off, so we tightened the rules and added the `HANDOFF END` line. The new version, and continuing from a note in another AI, are not tested yet.

## Good to know

- If the note does not end with `HANDOFF END`, it was cut off. Ask for the rest.

- Read the note before you share it. The AI can miss a detail or include something private.
- An AI can only hand off what it can still see. In very long chats, make a note before the limit, not after.
- Files do not travel with the note. Attach them again.

This is an independent project. It is not affiliated with or endorsed by Anthropic, OpenAI, Google or Microsoft. Product names belong to their owners.

## More free skills

- [customer-desk](https://github.com/iioztekinn-spec/customer-desk): answer a batch of customer messages in one pass
- [text-desk](https://github.com/iioztekinn-spec/text-desk): get only the sentences that need fixing

## Contact

Made by ioztekin. Questions and ideas: [iioztekinn@gmail.com](mailto:iioztekinn@gmail.com). Please do not send customer data or other private details.

## License

[MIT](LICENSE). Use it, change it, share it.
