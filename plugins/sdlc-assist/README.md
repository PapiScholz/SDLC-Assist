# sdlc-assist

An SDLC phase router for coding agents. It tells the agent where work on a code repository stands, in four plain steps and per stage of a staged plan, and points to the skill that does the next step. Spec-anchored: the spec stays the record of decisions and its header tracks the phase; code is not generated from it.

The developer's workflow has four steps: (1) state the situation, (2) the agent writes the spec and the developer approves it, (3) the agent writes the plan and the developer approves it, (4) implement, test and ship. A large plan splits into stages; each stage repeats steps 3 and 4. The six internal phases map onto those steps (`initial` 1, `analysis` 2, `planning` 3, `development`/`testing`/`deployment` 4). The skill informs the agent; the agent tells the developer in one plain sentence, in their language, and proceeds.

**Not for research or non-code tasks.** It acts only on work about a code repository with specs.

It ships eight skills: the router `sdlc`, five own skills (`sdlc-spec`, `sdlc-plan`, `sdlc-debugging`, `sdlc-qa-gate`, `sdlc-release`) and two vendored unmodified from `addyosmani/agent-skills` (`incremental-implementation`, `test-driven-development`). `sdlc-spec` and `sdlc-plan` are written for this plugin; `addyosmani/agent-skills` is their origin. With `superpowers` installed, development names its `test-driven-development` first; without it, the bundled copy.

It also ships four reviewer agents (`comprehension`, `code-check`, `design`, `readiness`) for the cold review that `sdlc-spec` and `sdlc-plan` offer before each approval. They run only when you say yes (about 12,000 tokens each on a one-page `feature.md`), read only, start without `CLAUDE.md` (Claude Code v2.1.271 or later), and report in the chat; nothing is written to your repository. The idea comes from `google/elephant-goldfish-model` (Apache-2.0); the profiles are written for this plugin.

## Install

Claude Code plugin:

```
claude plugin marketplace add PapiScholz/SDLC-Assist
claude plugin install sdlc-assist@sdlc-assist
```

Then, in any repository, describe the work or say "where are we". The command form is `/sdlc-assist:phase`, and `/sdlc-assist:phase close` runs close mode.

**See the cycle yourself.** `/sdlc-assist:status` prints the active cycle's folder, the spec's `Phase`/`Status`, whether `plan.md` and `tasks.md` exist, the stage, the step, the next open task and the tasks done. A script computes it from the files and git before the agent sees it, so it does not depend on the agent reporting, and the `sdlc` skill is not loaded. It shows file state, not intent: "next" is the first open task.

**Runs on its own in Claude Code.** Installing the plugin from the marketplace enables a `UserPromptSubmit` hook that adds one line (stage, step, next action) to the agent's context inside a repository with an active cycle, on a prompt only when the line changed since the last one in that session, and prints nothing anywhere else. Installing the skills with `npx skills add` does not install the hook; then the skill is invoked by name. The hook runs with `node` (20 or newer) on your PATH; without it the hook cannot run (the skills and commands still work).

Other hosts (OpenCode, Codex, Cursor) install the same skills through the skills CLI; the commands, the phase table and the full documentation are in the repository: https://github.com/PapiScholz/SDLC-Assist

## Overlap with other plugins

The vendored `test-driven-development` and `incremental-implementation` (kept byte-identical to `addyosmani/agent-skills`, with their own broad triggers), `sdlc-debugging` and `sdlc-release` cover ground that Superpowers' `test-driven-development` and `systematic-debugging` and `release-engineer` also cover. The router names the Superpowers skill first when it is installed, but the agent can still load either one, and each bundled skill adds context (the router and the TDD skill are about 16 KB of text each, roughly 4,000 tokens). The plugin installs as a whole; to get only the router, use `npx skills add PapiScholz/SDLC-Assist --skill sdlc`.

## What it reads and does

The scripts under `skills/sdlc/bin/` read files in the repository being analysed and run read-only git queries. They install nothing, send nothing anywhere, and run the project's test suite only behind an explicit flag. Details in `SECURITY.md` at the repository root.

## License

MIT, see `LICENSE`. Vendored skills keep their upstream MIT license (each folder has a `VENDORED.md`).
