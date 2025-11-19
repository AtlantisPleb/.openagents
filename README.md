Here we are going to put projects and skills and logs and anything else that our agents are going to need to be effective. This is like the user home directory. And for now, this will be unstructured data. Eventually, we may standardize some of it when the agents want more structured data. But what I need to do now is work for client number two. Directories ~/code/tiara and ~/code/tealdragon. I want to get the project of theirs to the next milestone, and while doing that, build out our software forge process, which is the idea of we're taking a spec from a user and turning it into software in a completely automated fashion. Our codebase ~/code/mael has the agent code we'll be using to interact with this codebase. Check its ~/code/mael/daemons/ folder, that's probably where the agent reading this is running from.

Agent, I want you to figure out some appropriate way of logging your thoughts and interactions in this folder and then document it so future agents can do things the same way. Use this as your scratchpad.

Note that this ~/.openagents dir is also a git repo so you should commit your changes and push


## Project Doer (mael)

- Command: `bun run pd`
- Behavior:
  - Exits immediately if `~/.openagents` is missing.
  - Starts a Claude Code ACP session in read-only mode (FS `readTextFile` only).
  - Seeds the prompt with a shallow snapshot of `~/.openagents` to guide exploration.
  - Streams agent message text to stdout.
  - Logs all events as NDJSON lines.

- Logs:
  - Path: `~/.openagents/logs/project-doer/run-<ISO>.ndjson`
  - Each line: JSON with at least `ts` and `event`
  - Events: `initialize.result`, `newSession.result`, `sessionUpdate`, `prompt.request`, `prompt.result`

- Example NDJSON line:
  `{"ts":"2025-11-18T20:00:21.662Z","event":"sessionUpdate","sessionId":"…","update":{"sessionUpdate":"agent_message_chunk","content":{"type":"text","text":"…"}}}`

- Suggested workflow after a run:
  ```sh
  cd ~/.openagents
  git add logs/project-doer
  git commit -m "project-doer: record run $(date -Iseconds)"
  git push
  ```

## Suggested Directory Structure

- `logs/`
  - `project-doer/` — NDJSON logs for project-doer runs
  - `bridge/` — logs from bridge or other tools (optional)
- `notes/` — freeform notes, plans, decisions
- `projects/` — per-project state (e.g., tricoder, tiara, tealdragon)
- `skills/` — reusable skills, prompts, snippets
- `sessions/` — session indexes or summaries (optional)

## Conventions & Safety

- Favor read-only interactions unless a task requires edits.
- Keep secrets out of plaintext; prefer environment variables or local keychains.
- Large artifacts (models, datasets) should be referenced or stored outside git, or compressed if committed.

## Related Scripts (context)

- `bun run cc` — pairs an in-process Claude Code session with the web UI and (in that script) persists events to Convex. Not required for project-doer but useful for interactive debugging.

## Future Improvements

- Maintain a `latest.ndjson` symlink for quick tailing.
- Optional per-session log files (e.g., `session-<id>.ndjson`).
- Automatic compression/rotation of older logs.
