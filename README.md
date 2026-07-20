<p align="center">
  <img src="./assets/readme/hero.svg" width="100%"
       alt="oculo-mcp — a Model Context Protocol bridge that gives Claude Code a real browser. Diagram: Claude Code connects over stdio to the oculo-mcp bridge, which forwards calls over local HTTP on port 19516 to the Oculo browser.">
</p>

<p align="center">
  <a href="#get-started"><b>Get started</b></a>&nbsp; · &nbsp;
  <a href="#the-7-tools"><b>The 7 tools</b></a>&nbsp; · &nbsp;
  <a href="#how-it-works"><b>How it works</b></a>&nbsp; · &nbsp;
  <a href="https://claude.com/claude-code"><b>Claude Code</b></a>
</p>

<p align="center">
  <img src="./assets/readme/session.svg" width="100%"
       alt="Terminal transcript: the user asks Claude Code to go to github.com and search for 'electron browser'. Claude calls Oculo's act tool to navigate, fill to enter the search and submit, and read to extract results, then reports it found 5 results with a screenshot saved and no API key used.">
</p>

## What it is

**oculo-mcp** is a tiny [Model Context Protocol](https://modelcontextprotocol.io) server that connects [Claude Code](https://claude.com/claude-code) in your terminal to the **Oculo** browser. Once it's registered, Claude can drive a real browser on your machine — navigate pages, click, fill forms, take screenshots, upload and download files, run JavaScript, and generate media — using plain-language requests.

**Oculo** is a free AI-powered desktop browser (an Electron app) that exposes 7 built-in tools any AI can call to interact with web pages. Think of it as Chrome with an AI co-pilot. The bridge in this repo is what lets Claude Code speak to it.

> **Download Oculo:** [oculo.app](https://github.com/xidik12/oculo-mcp) *(coming soon)*

## Why it's different

- **A real browser, not a scraper.** Claude works the actual page — real clicks, real forms, real screenshots, real downloads.
- **Everything stays local.** Claude Code talks to Oculo over `localhost` only. No data leaves your machine.
- **No API keys for the bridge.** The proxy needs no account and no cloud service to run.
- **One small dependency.** A single `.mjs` file over the official MCP SDK — nothing else to audit.

<h2 id="how-it-works">
  <img src="./assets/readme/section-how.svg" width="100%" alt="How it works — stdio in, local HTTP out">
</h2>

<p align="center">
  <img src="./assets/readme/architecture.svg" width="100%"
       alt="Left-to-right flow: Claude Code speaks MCP over stdio to the oculo-mcp bridge; the bridge reads the port and auth token from ~/.oculo-port, then forwards each tool call as an HTTP POST to /mcp on localhost port 19516; the Oculo browser runs the action on the live web page and relays the result back. Everything runs locally.">
</p>

1. Oculo runs a local HTTP server and writes `~/.oculo-port` on startup, in the format `port:token`.
2. Claude Code launches this bridge over **stdio** and sends it MCP `tools/list` and `tools/call` requests.
3. The bridge reads `~/.oculo-port`, then forwards each call as an authenticated **HTTP POST** to `/mcp` on `localhost` (default port `19516`).
4. Oculo executes the action in its browser and returns the result, which the bridge relays straight back to Claude Code.

If Oculo isn't running, the bridge fails gracefully — it reports that Oculo needs to be launched instead of erroring out the session.

<h2 id="get-started">
  <img src="./assets/readme/section-start.svg" width="100%" alt="Get started — one command, no API keys">
</h2>

**Requirements:** [Oculo](https://github.com/xidik12/oculo-mcp) browser · [Claude Code](https://claude.com/claude-code) CLI · Node.js 18+

**1. Install and open Oculo.** Launch the browser app so it starts its local server.

**2. Register the bridge with Claude Code** — run this once:

```bash
claude mcp add oculo -- npx oculo-mcp
```

Prefer a global install?

```bash
npm install -g oculo-mcp
claude mcp add oculo -- oculo-mcp
```

**3. Use it.** Open a Claude Code session and just ask — Oculo's tools are now available:

```text
You: Go to github.com and search for "electron browser"

Claude: I'll use Oculo to browse.
  → act({ action: "navigate", url: "https://github.com" })
  → fill({ fields: { "Search": "electron browser" }, submit: true })
  → read({ what: "search results" })
  Found 5 results: ...
```

<h2 id="the-7-tools">
  <img src="./assets/readme/section-tools.svg" width="100%" alt="The 7 tools — one bridge, seven browser capabilities">
</h2>

Once connected, Claude Code can call these seven Oculo tools:

| Tool | What it does |
|------|--------------|
| **page** | See what's on screen — headings, buttons, forms, links |
| **act** | Click, type, navigate, scroll, screenshot, upload, download |
| **fill** | Fill form fields by label matching |
| **read** | Extract structured data (lists, tables, cards) |
| **run** | Chain multiple actions into one pipeline |
| **devtools** | Console, inspect, evaluate JS, network, DOM |
| **media** | Generate images and videos from text prompts |

<details>
<summary><b>All <code>act</code> actions</b></summary>

<br>

`click` · `doubleClick` · `tripleClick` · `rightClick` · `clickAtPoint` · `type` · `focus` · `clear` · `selectAll` · `copy` · `paste` · `navigate` · `back` · `forward` · `reload` · `newTab` · `scroll` · `scrollIntoView` · `press` · `hover` · `select` · `wait` · `waitForElement` · `dragAndDrop` · `evaluate` · `getAttribute` · `upload` · `login` · `screenshot` · `download` · `listDownloads` · `readFile` · `clipboardImage` · `switchTab` · `closeTab`

</details>

## License

[MIT](./LICENSE) © Salakhitdinov Khidayotullo
