<p align="center">
  <img src="https://github.com/openclaw.png" alt="OpenClaw" width="120" />
</p>

# OpenClaw Devcontainer

A ready-to-use devcontainer for [OpenClaw](https://github.com/openclaw/openclaw) — your personal AI assistant that runs on any platform.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?hide_repo_select=true&ref=main&repo=Dijnie/openclaw-starter-kit)
[![Open in Firebase Studio](https://cdn.idx.dev/btn/open_dark_32.svg)](https://studio.firebase.google.com/new?template=https://github.com/Dijnie/openclaw-starter-kit)

---

## Dev Environment

This devcontainer installs OpenClaw via the official installer (`https://openclaw.ai/install.sh`) inside a pre-configured Node 24 environment.

**Included:**
- Node.js 24 (bookworm)
- GitHub CLI
- Docker-in-Docker (for sandbox isolation)
- Ports `18789` (Gateway) and `18790` (Bridge) forwarded automatically

## Getting Started

### 1. Open in Codespaces or VS Code

Click the badge above to open in GitHub Codespaces, or clone this repo and reopen in VS Code with the Dev Containers extension.

On container creation, the `setup.sh` script will automatically run:

```sh
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh | bash
```

### 2. Start the Gateway

```sh
openclaw gateway --port 18789 --verbose
```

If everything is working, you'll see the gateway listening on port `18789`.

### 3. Run the Onboard Wizard (optional)

To set up channels (WhatsApp, Telegram, Slack, Discord, etc.) interactively:

```sh
openclaw onboard
```

## Screen Layout

We recommend splitting your editor into two panes — the README on the left, terminal on the right.

Whenever you see a bash snippet, paste it into the terminal for immediate feedback.

## Environment Variables

The devcontainer pre-sets the following variable:

| Variable | Value |
|---|---|
| `OPENCLAW_STATE_DIR` | `/home/node/.openclaw` |

See the [OpenClaw docs](https://docs.openclaw.ai) for the full variable reference.

## Ports

| Port | Service |
|---|---|
| `18789` | OpenClaw Gateway (HTTP + WebSocket) |
| `18790` | OpenClaw Bridge |

## Table of Contents

### 1. [Getting started](https://docs.openclaw.ai/start/getting-started)

Full beginner guide covering auth, pairing, and channel setup.

### 2. [Onboarding wizard](https://docs.openclaw.ai/start/wizard)

Step-by-step interactive setup for gateway, workspace, and channels.

### 3. [Models & providers](https://docs.openclaw.ai/concepts/models)

Configure API keys, model selection, and failover across OpenAI, Anthropic, Gemini, and more.

### 4. [Docker setup](https://docs.openclaw.ai/install/docker)

Run OpenClaw as a persistent service using the included `docker-compose.yml`.

### 5. [Updating](https://docs.openclaw.ai/install/updating)

How to switch channels (`stable`, `beta`, `dev`) and keep OpenClaw up to date.
