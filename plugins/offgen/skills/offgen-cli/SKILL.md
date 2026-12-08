---
name: offgen-cli
description: Work with offgen from the shell through the `offgen` CLI - offgen projects (local folders or cloud), chats with the offgen agent, automations, skills, design systems and connectors, and rendering, reading or validating PowerPoint, Word and Excel files. Use when the user mentions offgen, an offgen project, chat, automation, skill, design system or connector, or wants to check an Office file.
---

# offgen CLI

Resolve the command once: `$OFFGEN_CLI_COMMAND` if it is set, otherwise `offgen`. If it can't run, report the exact error and stop.

Run `offgen guide` once before any other offgen command and follow it: it matches the installed version.

- Add `--json` to every command: `{"ok":true,"result":...}` or `{"ok":false,"error":{"code","message","hint"}}`.
- Exit 3: needs sign-in. 69: needs the offgen desktop app. 75: the offgen agent waits for an answer (`offgen chat answer`).
- Ctrl-C only detaches from a chat; the run goes on.
