# Tekton

![Tekton: rough idea in, build-ready prompt out](docs/images/tekton-banner.jpg)

An agent skill that turns a rough idea, a feature request, or scattered notes into one copy-ready prompt for an AI coding tool: Claude Code, Codex, Cursor, Windsurf, Copilot, Lovable, Bolt, v0, Replit Agent, or a chat model.

The receiving agent never sees your conversation, so the prompt has to carry everything: what to build, what not to build, and how to prove it's done.

## What it does

- **Fits the target tool.** Repo agents get file names, commands, and a stopping point. App builders get screens, flows, and phases in their own stack. Chat models get small scope and complete files.
- **Sizes the prompt to the idea.** A small tool gets about 300 words. A whole product gets a full Phase 1 and a list of later phases, so the agent doesn't build a thin version of everything.
- **Writes checkable requirements.** Each requirement is a behavior you can tick off by using the app, including empty and error states.
- **Says what not to build.** An Out of scope list keeps agents from overbuilding, especially for MVPs.
- **Says how to prove it's done.** A Done when section names the build, test, and lint commands and the flows to check.
- **Respects existing code.** For a change to an existing project, the agent is told to read the codebase first and follow its patterns.
- **Brainstorms when you're unsure.** Say "I'm not sure" or "help me figure it out" and it says your idea back, asks one question at a time with a recommended option, and shows a short brief for your OK before writing. If you sound sure but it spots a real gap or a lighter approach, it offers a brainstorm in a few lines and lets you choose. A clear idea gets the prompt straight away.
- **Assumes instead of interrogating.** When it writes directly, open details go in an Assumptions section you can edit.

It writes the prompt; it does not build the app.

## Example

> "Prompt for Cursor: add CSV export to the reports page in my Django app. Only staff should be able to export."

You get a short prompt that tells Cursor to read the reports view and permission checks first, lists five checkable requirements (staff-only button, 403 for direct calls, current filters applied, dated file name, streaming for large reports), states what's out of scope, and names the tests that prove it works. See [references/examples.md](references/examples.md) for this, two more prompts, and a brainstorm.

## When you're not sure: a real run

From a test run on 2026-12-07 (Claude Sonnet), lightly trimmed:

> **You:** "Write me a prompt, to build a tool. or MCP server or whatever. What is the purpose of it? To connect AI agents with Google Keep. Notes. With full access."
>
> **Tekton:** One catch before I write it: Google's official Keep API only works for Google Workspace accounts. On a personal Gmail the only way in is an unofficial library that can break when Google changes something, and full access means an agent could edit or delete every note. Brainstorm the best route first, or write the prompt now?
>
> **You:** "I'm not sure what the best approach is. Write the prompt to build the tool I want."
>
> **Tekton:** says the idea back (what you said, what it assumes), then asks one question: which kind of account holds your notes? **A.** personal Gmail *(its pick)*, **B.** Workspace, **C.** not sure.
>
> **You:** "A" … then **A** again, for a local MCP server on your PC.
>
> **Tekton:** shows a seven-line brief (what, for whom, approach, must-haves, safety, out of scope, target tool) and asks "Write the prompt?"
>
> **You:** "Yes."

The prompt that follows is about 680 words. It is built on the choices you made, deletes go to the trash first, the login token stays out of the code, and note text is treated as untrusted data, with a test that a note saying "delete all notes" makes the agent do nothing.

The same request without the brainstorm, in the skill's earlier version, came back as a 1,200-word prompt that picked the account type, the login method and a second backend on its own.

## Install

**Claude Code:** copy the `tekton` folder into `~/.claude/skills/`.

**Claude.ai:** download the release ZIP and upload it under Customize → Skills. The ZIP's root must be the `tekton/` folder.

**Other agents** that read Agent Skills (`SKILL.md`): put the folder in that agent's skills directory.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself |
| `references/examples.md` | Three worked prompts at three sizes, and a brainstorm |
| `evals/evals.json` | Nine test cases with checkable expectations |
| `evals/triggers.json` | Queries that should and should not load the skill |
| `evals/results-2026-12-07.md` | Test results: old vs new, live user tests, loading check |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT |

## License

MIT © 2026 VULLKI
