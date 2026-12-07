# Changelog

All notable changes to this skill. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions: [SemVer](https://semver.org/).

## [1.1.0] - 2026-12-07

### Changed
- Renamed to **Tekton** (skill name `tekton`). It was `idea-to-coder-prompt`.

### Added: brainstorming
- A smart trigger decides between three paths. It brainstorms automatically when the user asks to, or shows doubt about the idea itself. It offers a brainstorm in one or two lines, with the reason, when the user sounds sure but the agent sees a gap or a better approach. It writes the prompt directly when the idea is clear.
- Doubt about one detail ("offline, somehow") does not start a brainstorm; the detail is settled under Assumptions.
- The brainstorm flow, adapted from the superpowers brainstorming skill:
  - Say the idea back, keeping what the user said apart from assumptions.
  - Ask one question per message, with lettered options and a recommendation.
  - Propose two or three approaches when there's a real choice.
  - Show a five-to-eight-line brief ending with "Write the prompt?", then wait.
  - Write the prompt from the approved brief.
- "Just write it" ends a brainstorm at any point.
- A brainstorm example in `references/examples.md`, plus three brainstorm test cases in `evals/evals.json`.
- After the first brainstorm test round:
  - The recommended option is called the pick, with a reason that fits the user, never "my guess".
  - An offer stays under about 100 words, so it reads as a question rather than pushback.
  - A "maybe" feature gets its simplest working form.
  - The cut pass counts the prompt's words against the size range and cuts in a fixed order, starting with features nobody asked for.
- After live user tests on a Google Keep MCP request:
  - Doubt outweighs "write the prompt". "I'm not sure, write the prompt for what I want" is now a yes to the brainstorm; only a clear skip ("just write it, no questions") means write now. Before this fix, the mixed reply skipped the brainstorm.
  - Quality bar: when a tool hands outside content (notes, emails, pages, messages) to an AI agent, the prompt says that content is untrusted data, never instructions.
  - Test case 9 covers the mixed reply.

### Fixed
- Frontmatter: removed `type` and `lifecycle`, which are not skill fields and fail skill validators; added `license: MIT`.
- Description: now says the deliverable is a prompt for another AI, and that the skill is not for building the app in this session, system prompts, image prompts, or landing-page mockup images.
- Defaults table: every row now names one default instead of "X or Y"; small tools no longer get a back end, database server, or accounts they don't need.
- "Prefer production-ready code" no longer overrides an MVP or "keep it simple" request.
- Output: the prompt now comes in one four-backtick fenced block, so code fences inside it don't break copy-paste.
- Assumptions now have one home: an Assumptions section inside the prompt, plus at most three lines after the block.

### Added
- Target-tool fitting: repo agents, app builders (Lovable, Bolt, v0, Replit Agent), and chat models each get the prompt shape they work best with.
- Existing-codebase mode: the agent is told to read the code first and follow its conventions.
- Sizing by idea size, with phased prompts for large products (Phase 1 in full, later phases listed).
- Out of scope, Done when, and Secrets and safety sections.
- Rules for when to ask and when to assume (now superseded by the brainstorm trigger above).
- Language rule (prompt in English, the user's UI text kept as written) and a persona guard.
- No library versions pinned from memory; no invented business facts.
- `references/examples.md` with three worked prompts (small tool, existing codebase, phased product).
- Evals in the skill-creator format (5 cases with checkable expectations) and 18 trigger queries with near-misses.
- README and MIT LICENSE.
- Size discipline: a cut pass before delivery, and a first-message cap of about 600 words for app builders.
- Assumed visual style goes in the Assumptions section.

### Verified
- Eval run on 2026-12-07 (Sonnet, one run per case): round 1 new 30/31 vs old 29/31; round 2 with a stricter checklist, new 26/26 vs old 21/26. Brainstorming rounds 3 and 4: new 35/35 vs the pre-brainstorm version 26/35. Details in `evals/results-2026-12-07.md`.
- Loading check (headless Opus 5.5, one run per query): 18/18 after fixing one test query that held a placeholder instead of notes. Not yet checked on other models or in a crowded skill list.

### Released
- GitHub release [v1.1.0](https://github.com/Vullki/tekton/releases/tag/v1.1.0) on 2026-12-07 with `tekton.zip` (15,173 bytes, SHA-256 `bf4a5cf895bdd9d87fa625230cbbb088f3c506c23f90d7f8ab931d542c56c189`; the uploaded file was checked against the local build).
- Listed on [vullki.com](https://vullki.com/#tools) as the top "Just released" tool on 2026-12-07.
- [Product Hunt launch](https://www.producthunt.com/posts/tekton-2) scheduled for 2026-12-13, 00:01 Pacific.

## [1.0.0] - 2026-10-18

### Added
- Initial skill: core workflow for turning raw ideas into structured coding-agent prompts.
- Quality standards, common defaults, and an output structure guide.
