# DK Sandbox User Guide

DK Sandbox is a desktop workspace for coordinating AI coding agents on your computer. It organizes agents, tasks, terminals, shared notes, and integrations. The app is free; AI provider subscriptions and API usage are separate.

## First launch

1. Choose the technical or plain-language setup style.
2. Read the welcome overview, then choose the folder DK Sandbox will use for its local workspace (the “hive”). Choose a folder you can access and have enough disk space for.
3. Pick an orchestrator engine and model. The orchestrator coordinates work between agents. The selected CLI must already be installed and signed in, or otherwise configured. Use the availability check in setup; if it reports the engine is missing, install/configure that provider’s CLI and check again, or choose another available engine.
4. Choose the project folders agents may work in and review the permission choices. Start with a test project if you are unsure.
5. Finish setup. The office view opens after the local workspace is initialized.

## Everyday work

### Add an agent

Use the add-agent control from the office or team view. Give the agent a clear role and goal, choose its engine/model, and select a workspace folder and character. Agent engines must be installed and available on your machine. Open an agent’s terminal to see its command output or continue its work.

### Delegate work

Open the Command Center/task board, create a task with a concrete outcome, and assign it to an agent. Track its state on the board. Use agent mailboxes for direct coordination and the shared memory area for durable notes that other agents should be able to find.

### Use the office and focus view

The office floor shows the team and activity. Select an agent to open its details or terminal. Use focus mode when you want to concentrate on one agent’s terminal without the wider office view.

## Configure the workspace

Open **Settings** from the gear control. Available sections include:

- **AI Engines**: configure available agent engines and default models.
- **Integrations**: set up services, webhook triggers, and integration credentials.
- **MCP / Skills**: connect Model Context Protocol servers and manage agent skills where supported.
- **Safety and budgets**: set token budgets and related guardrails for agent activity.
- **Appearance and language**: adjust the interface.

Use the folder/file and Git views to inspect project files, edit supported files, and review repository history. Keep credentials in the integration settings rather than in project notes or source files.

## Schedules and integrations

Configure schedules and webhook triggers in the Command Center or Integrations settings. Slack and other integrations require the relevant credentials and permissions from those services. Test a trigger with a low-impact action before relying on it for important work. Remote access or tunnels, when enabled, can expose a local endpoint; only share access with people you trust.

## Troubleshooting

- **Setup says an engine is unavailable:** install the provider’s CLI, complete its sign-in, then return to setup and check again. You can also select another installed engine.
- **An agent cannot open a project:** confirm its selected folder is included in the workspace permissions and that your Windows account can read/write it.
- **A task does not progress:** open the agent terminal and check for a CLI sign-in, permission, network, or model error. Provider outages and quota limits are outside DK Sandbox.
- **Need a clean workspace:** use the workspace/hive controls to create or open another folder. Back up project data before moving or deleting workspace files.

## Costs and privacy

DK Sandbox itself has no paid app tier. Provider subscriptions, API calls, and local hardware are handled by the selected engine/model provider. Local projects, agent state, and integration settings are stored on your computer. Review the project’s `TELEMETRY.md` and Settings before deciding whether to enable any optional telemetry or integrations.

## Licensing

The source code includes its MIT license and third-party asset notices. See [LICENSE](./LICENSE), [LICENSE-ASSETS](./LICENSE-ASSETS), and [asset attribution](./src/renderer/src/assets/ATTRIBUTION.md). Keep those notices with redistributed copies.
