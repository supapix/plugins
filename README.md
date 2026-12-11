# Supapix for Claude and Codex

Connect your AI to [Supapix](https://supapix.ai) in one step. The `supapix` plugin adds:

- the Supapix MCP server (https://app.supapix.ai/mcp): your AI can list, read and build on your boards, as you. You sign in to Supapix and click **Allow** the first time.
- Supapix's skills: slide decks and design reviews, brands and design systems, diagrams, flows and sitemaps, task boards and plans, tables and charts, PRDs, codebase maps, project memory, file imports, photo editing, 3D, video and motion.
- `/supapix:open-board`: open one of your boards and get its link.

## Install

**Claude Code**

```sh
claude plugin install supapix --marketplace https://app.supapix.ai/integrations/claude-code/marketplace.json
```

Then start Claude Code, type `/mcp`, choose `plugin:supapix:supapix` and Authenticate.

**Claude.ai and Claude Desktop:** download https://app.supapix.ai/integrations/supapix-plugin.zip, then Customize → Plugins → Add → Upload plugin.

**Codex (CLI and the Codex app)**

```sh
curl -fsSL https://app.supapix.ai/integrations/supapix-codex.zip -o /tmp/supapix-codex.zip && mkdir -p ~/.supapix/codex-marketplace && unzip -oq /tmp/supapix-codex.zip -d ~/.supapix/codex-marketplace && codex plugin marketplace add ~/.supapix/codex-marketplace && codex plugin add supapix@supapix
```

Then start Codex and type `/mcp login supapix` to sign in. In the Codex app, open the Supapix plugin and connect it.

Added Supapix before with `claude mcp add` or `codex mcp add`? Remove that one (`claude mcp remove supapix`, `codex mcp remove supapix`) so your AI doesn't see every tool twice.

Step-by-step help: https://app.supapix.ai/help/ai-mcp-connections · All Supapix help: https://app.supapix.ai/help

MIT licence: see `LICENSE`.
