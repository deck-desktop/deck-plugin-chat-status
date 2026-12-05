# Chat status

Puts what is known about a chat's session beside its message box in Deck (Claude, Codex), as chips you
can click:

- **The branch** of the folder the agent runs in. Click it to switch to a recent branch, or to ask the
  agent to commit.
- **Lines changed** in the session (+ and −). Click it to ask the agent to review or commit them.
- **Usage** (Claude): how much of the five-hour (or weekly) limit is used. Click it for both limits and
  when each resets.
- **Cost**: what the session has cost so far, where the agent reports it.
- **How long** the session has run, for one begun in this run of Deck. Click it to copy the command that
  resumes it (`claude --resume`, `codex resume`).
- **Prompt cache**: how long the session's cache stays warm, where the agent says. Once it runs out ("Cold"), your next message
  sends the whole context again at full price, so a long session costs more to pick up again.

Settings choose which chips show, where they sit (either end of the box's row, or a line above the box), and which limit the usage chip
shows. The buttons that used to sit beside them (captures and tidy) are the Chat tools plugin now.

The figures are what the chat's agent reports, and what Deck counts itself where it does not (the
lines changed, the time), so they appear once a session has updated. A chip with nothing to show
stays hidden.

## Developing

```sh
npm run dev   # rebuild as you edit; each save shows in your test Deck
npm test      # how the chips write the figures
```

Needs a Deck with chat plugins (after 1.17.4). Permissions: `chat` and `processes` (git).
