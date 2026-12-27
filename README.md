# DK Sandbox

DK Sandbox is a free, local-first desktop app for coordinating a team of AI agents on your computer. Give agents roles, choose the CLI or model each one uses, and send work through a shared task board and memory space.

## Windows desktop app

**DK Sandbox 0.6.0 for Windows x64**

[Download the Windows installer](https://github.com/DilipkumarVM/DK-SANDBOX/releases/download/v0.6.0/DK-Sandbox-0.6.0-win-x64-setup.exe) · [Download the portable app](https://github.com/DilipkumarVM/DK-SANDBOX/releases/download/v0.6.0/DK-Sandbox-0.6.0-win-x64-portable.exe) · [All release files](https://github.com/DilipkumarVM/DK-SANDBOX/releases/tag/v0.6.0)

1. Download and run the setup executable.
2. Open **DK Sandbox** from the Start menu.
3. Choose a workspace and configure a supported agent CLI or local model in Settings.

The portable executable runs without installation. AI provider accounts and usage are configured separately.

The app is built from the Munder Difflin Classic source tree, which is MIT licensed. Its bundled pixel art and fonts have separate licenses; keep the included attribution notices when redistributing builds. This fork is branded as DK Sandbox and does not include a hosted service or paid app tier.

## Features

- Visual office floor, agent roles, individual terminals, and focus mode.
- Orchestrator, task board, agent mailboxes, shared memory, and local Git-backed hive.
- Multiple agent engines and custom commands, with per-agent model selection.
- Schedules, webhooks, Slack integration, MCP servers, skills, and local model endpoints.
- Agent files, editor, Git history, encrypted integration keys, token budgets, and safety controls.
- Windows, macOS, and Linux desktop packaging.

AI providers and CLI engines are separate services. Their subscriptions, API usage, and local hardware requirements are set by those providers; DK Sandbox itself is free and does not sell model access.

## Build

Requirements: Node 20–24 (Node 22 recommended), a C/C++ build toolchain for `node-pty`, and at least one supported agent CLI or local model endpoint.

```bash
npm install
npm run dev
```

Create a package for the current operating system with `npm run dist`, or use `npm run dist:win`, `npm run dist:mac`, or `npm run dist:linux` for a specific platform.

## Licensing

The source is under [MIT](./LICENSE). See [LICENSE-ASSETS](./LICENSE-ASSETS) and [asset attribution](./src/renderer/src/assets/ATTRIBUTION.md) for the bundled art and font terms. The upstream source's copyright and third-party notices remain included.
