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

## CLI Usage

Run the CLI entrypoint and pick a mode. Examples (pick the runner you have installed):

Using Bun:

```bash
bun index.ts wakeup
```

Using `tsx` (recommended for TypeScript without compiling):

```bash
npx tsx index.ts wakeup
```

Using the packaged `bin` after installing/linking the package locally:

```bash
# after `npm install -g` or `npm link` in this repo
cligram wakeup
```

What to expect after running `wakeup` / entering the CLI:

- **Main command:** `wakeup` — shows the banner and prompts you to choose a runtime (CLI vs Telegram).
- **CLI sub-mode menu:** after selecting CLI you'll see interactive choices:
  - `Agent Mode` — runs agent workflows and tools (approval flows, action tracking, safe file ops).
  - `Plan Mode` — open the planner and planning helpers (see `modes/plan/`).
  - `Ask Mode` — interactive Q&A helpers that use the `ai/` configuration.
  - `← Back to main menu` — return to the top-level selector.

Notes:

- The interactive menu is implemented in `modes/cli.ts` and uses `@clack/prompts` for selection.
- If you prefer a non-interactive flow, inspect `index.ts` and add commands via `commander` as needed.

## OpenRouter (AI) Setup

This project uses OpenRouter via the `@openrouter/ai-sdk-provider` package to provide AI models for agent workflows. The provider is configured in `ai/ai.config.ts` and the app reads credentials and the model id from environment variables.

Required environment variables:

- `OPENROUTER_API_KEY` — your OpenRouter API key.
- `OPENROUTER_DEFAULT_MODEL` — the model id you want to use (the value is passed to the provider at runtime).

Example `.env` file:

```env
OPENROUTER_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx
OPENROUTER_DEFAULT_MODEL=gpt-4o-mini
```

Set env vars on Windows (PowerShell):

```powershell
$env:OPENROUTER_API_KEY = "sk-xxxxxxxx"
$env:OPENROUTER_DEFAULT_MODEL = "gpt-4o-mini"
```

Or on macOS / Linux:

```bash
export OPENROUTER_API_KEY="sk-xxxxxxxx"
export OPENROUTER_DEFAULT_MODEL="gpt-4o-mini"
```

Where the code uses these values:

- `ai/ai.config.ts` — creates the provider with `createOpenRouter({ apiKey: process.env.OPENROUTER_API_KEY })` and returns the provider bound to `process.env.OPENROUTER_DEFAULT_MODEL`.

Notes and tips:

- Obtain an API key by signing up at OpenRouter and creating an API key in your account dashboard.
- Choose an appropriate model id for your use case; the runtime value is passed straight to the provider so you can swap models without code changes.
- The package `@openrouter/ai-sdk-provider` is already included in `package.json` dependencies.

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

## Telegram Integration

CliGram includes Telegram integration hooks under `modes/telegram/` for building bots and handling chat-driven workflows.

Prerequisites:

- Create a Telegram bot via BotFather and obtain the `BOT_TOKEN`.
- Install dependencies (already declared in `package.json`): `telegraf`.

Environment variables (example `.env`):

```
TELEGRAM_BOT_TOKEN=123456:ABC-DEF_YourBotTokenHere
```

Quick start (run a Telegram mode):

```bash
# Start the CLI which will initialize modes including Telegram handlers
npx tsx index.ts --mode telegram
```

Example snippet (initialize `Telegraf` inside `modes/telegram/index.ts`):

```ts
import { Telegraf } from "telegraf";

const bot = new Telegraf(process.env.TELEGRAM_BOT_TOKEN!);
bot.start((ctx) => ctx.reply("CliGram bot active"));
bot.on("text", (ctx) => handleTelegramMessage(ctx.message.text));
bot.launch();
```

See `modes/telegram/` for handlers, session management, and approval flows wired into agent workflows.

## Firecrawl (mendable/firecrawl-js) Integration

This project includes `@mendable/firecrawl-js` for web crawling and content extraction used by AI agents.

Prerequisites:

- Obtain an API key or credentials for Firecrawl if required by your deployment.
- The dependency is already listed in `package.json`.

Environment variables (example `.env`):

```
FIRECRAWL_API_KEY=your_firecrawl_api_key_here
```

Usage example:

```ts
import Firecrawl from "@mendable/firecrawl-js";

const client = new Firecrawl({ apiKey: process.env.FIRECRAWL_API_KEY });
const page = await client.fetch("https://example.com");
console.log("Title:", page.title);
```

Typical patterns:

- Use Firecrawl in `ai/` or mode orchestrators to fetch and summarize web content for prompts.
- Respect robots.txt and rate limits when crawling external sites.

## Security & Secrets

- Never commit `.env` or credentials to source control. Add `.env` to `.gitignore`.
- Use environment-provided secrets (CI/CD or OS-level env vars) for production runs.
