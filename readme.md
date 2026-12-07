# Kuali Connector

**Connect Kuali to your AI assistant.**

The Kuali Connector is a **local MCP server** that lets Claude, Copilot, Gemini, Codex, and any other AI client which supports local MCP servers work directly with your Kuali instance — pull data, build apps, move workflows, and run reports in plain English. It also works as a full-featured CLI for scripting and automation. (ChatGPT isn't supported yet — it only supports hosted MCP servers.)

## 👉 Learn more

### **<https://www.kuali.co/platform/kuali-connector>**

## Quick install

```bash
# macOS / Linux
curl -fsSL https://connector.kuali.co/install.sh | sh
```

```bash
# Homebrew
brew update && brew install kualico/tap/kuali
```

```powershell
# Windows (PowerShell)
irm https://connector.kuali.co/install.ps1 | iex
```

Or download a binary from the [latest release](https://github.com/kualico/kuali-connector/releases/latest).

## What's in this repository

- **Release binaries** — [latest release](https://github.com/kualico/kuali-connector/releases/latest)
- **Documentation source** — [`docs/`](./docs) is published to <https://connector.kuali.co>, which currently redirects to <https://www.kuali.co/platform/kuali-connector>; the install scripts there are still served directly
- **Issues and feature requests** — [file one here](https://github.com/kualico/kuali-connector/issues)

## Contributing to the docs

See [`developer.md`](./developer.md) for local development, deploy, and release-workflow details.
