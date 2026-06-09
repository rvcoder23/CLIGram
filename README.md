# CliGram

CliGram is a developer-focused command-line application that integrates Telegram workflows, AI helpers, and modular runtime "modes" to automate agent-like tasks from the terminal.

## Key Features
- CLI-first architecture with pluggable modes (CLI, ask, plan, Telegram integration)
- Agent tooling: approval flows, action tracking, and safe file operations
- AI integration points under `ai/` for configurable AI behaviors
- Extensible mode handlers in `modes/` for building custom flows

## Requirements
- Node.js (v18+) or Bun (recommended for direct TypeScript execution)
- Git (optional)

## Quickstart

1. Install dependencies:

```bash
npm install
```

2. Run the CLI (choose a TypeScript runner that suits your setup). Examples:

Using Bun (if installed):
```bash
bun index.ts
```

Using npx with `tsx` or `ts-node` (install if needed):
```bash
npx tsx index.ts
# or
npx ts-node-esm index.ts
```

3. For a packaged JS workflow, compile the TypeScript files and run with Node.

## Common Commands
- `node index.ts --help` or the equivalent runner shows available CLI options.
- The project exposes a CLI entry (`bin`) named `cligram` in `package.json`.

## Project Structure

- `index.ts` — CLI entrypoint and bootstrap for modes.
- `ai/` — AI configuration and initialization (`ai.config.ts`, `index.ts`).
- `modes/` — Core mode implementations and mode-specific orchestrators:
	- `modes/cli.ts` — primary CLI mode launcher.
	- `modes/agent/` — agent utilities and workflows (action tracking, approval, tools).
	- `modes/ask/` — interactive "ask" orchestrator.
	- `modes/plan/` — planning helpers and planner implementation.
	- `modes/telegram/` — Telegram-specific integrations and handlers.
- `todo-app/`, `todo-list-app/` — example or sample apps and plans.
- `tui/` — terminal UI helpers used by some modes.

## Important Files

- `modes/agent/action-tracker.ts` — tracks staged file/system actions and their approval state.
- `modes/agent/agent-tools.ts` — safe helpers to perform file operations and shell commands.
- `modes/agent/approval.ts` — interactive approval flow for staged changes.
- `ai/ai.config.ts` — configure AI provider keys and defaults.

## Development notes
- The repository is TypeScript-first and uses modern `tsconfig.json` settings (ESNext target, module=Preserve).
- Type checking is enabled via `tsc --noEmit` (configured in `tsconfig.json`).

Suggested development workflow:

```bash
# Install dependencies
npm install

# Run type-checks
npx tsc --noEmit

# Run the app in dev with Bun or tsx
bun index.ts
# or
npx tsx index.ts
```

## Extending CliGram
- Add new modes under `modes/` and register them in `index.ts`.
- Implement AI behavior in `ai/` and expose configuration in `ai.config.ts`.
- Use the agent tools in `modes/agent/` to stage and approve file changes safely.

## Contributing
Feel free to open issues or pull requests. Keep changes scoped and add tests for new features.

## License
This repository does not include a license file. Add one if you plan to publish or share the code broadly.

---

If you want, I can also:
- run a quick type-check and list any TypeScript errors,
- or update the `package.json` `bin` entry and npm scripts for a smoother developer experience.
