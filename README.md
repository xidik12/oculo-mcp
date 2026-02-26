# oculo-mcp

MCP bridge for connecting [Claude Code](https://claude.com/claude-code) to the [Oculo](https://github.com/xidik12/oculo-mcp) browser.

This lets Claude Code in your terminal control Oculo's browser — navigate pages, click buttons, fill forms, take screenshots, upload files, generate images, and more.

## What is Oculo?

Oculo is a free AI-powered desktop browser with 7 built-in tools that any AI can use to interact with web pages. Think of it as Chrome with an AI co-pilot.

**Download Oculo:** [oculo.app](https://github.com/xidik12/oculo-mcp) *(coming soon)*

## Setup

### Step 1: Install Oculo

Download and install the Oculo browser app. Open it so it starts its local server.

### Step 2: Register with Claude Code

Run this once in your terminal:

```bash
claude mcp add oculo -- npx oculo-mcp
```

Or if you prefer to install globally:

```bash
npm install -g oculo-mcp
claude mcp add oculo -- oculo-mcp
```

### Step 3: Use it

Open a Claude Code session. Oculo's browser tools are now available:

```
You: Go to github.com and search for "electron browser"

Claude: I'll use Oculo to browse.
  → act({ action: "navigate", url: "https://github.com" })
  → fill({ fields: { "Search": "electron browser" }, submit: true })
  → read({ what: "search results" })
  Found 5 results: ...
```

## Available Tools

When connected, Claude Code gets access to these 7 tools:

| Tool | What it does |
|------|-------------|
| **page** | See what's on screen — headings, buttons, forms, links |
| **act** | Click, type, navigate, scroll, screenshot, upload, download |
| **fill** | Fill form fields by label matching |
| **read** | Extract structured data (lists, tables, cards) |
| **run** | Chain multiple actions into one pipeline |
| **devtools** | Console, inspect, evaluate JS, network, DOM |
| **media** | Generate images/videos from text prompts |

### Act Actions

`click` `doubleClick` `tripleClick` `rightClick` `clickAtPoint` `type` `focus` `clear` `selectAll` `copy` `paste` `navigate` `back` `forward` `reload` `newTab` `scroll` `scrollIntoView` `press` `hover` `select` `wait` `waitForElement` `dragAndDrop` `evaluate` `getAttribute` `upload` `login` `screenshot` `download` `listDownloads` `readFile` `clipboardImage` `switchTab` `closeTab`

## How It Works

```
Claude Code ↔ stdio ↔ oculo-mcp ↔ HTTP (localhost:19516) ↔ Oculo browser
```

1. Oculo runs a local HTTP server on port 19516 and writes `~/.oculo-port` with the port and auth token
2. This MCP bridge reads that file and forwards tool calls from Claude Code to Oculo
3. Oculo executes the action in its browser and returns the result
4. The bridge relays the result back to Claude Code

Everything runs locally. No data leaves your machine. No API keys needed for the bridge itself.

## Requirements

- [Oculo](https://github.com/xidik12/oculo-mcp) browser (must be running)
- [Claude Code](https://claude.com/claude-code) CLI
- Node.js 18+

## License

MIT
