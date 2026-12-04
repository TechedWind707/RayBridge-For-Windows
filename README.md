# RayBridge

MCP server that bridges Raycast extensions to any MCP-compatible client.

Discovers locally installed Raycast extensions, loads their tool definitions, and serves them over the [Model Context Protocol](https://modelcontextprotocol.io/) via stdio or HTTP.

![RayBridge TUI](screenshot.png)

## Status: read this first

Raycast shipped its own **Raycast MCP** server in **v2.13 (November 18, 2026)** — a native, first-party way to let agents drive Raycast extensions. If you have [Raycast Pro](https://www.raycast.com/pro), use that instead of this project. It has first-class access to Raycast's own storage, so it doesn't need token workarounds or API shims.

RayBridge is still useful when:

- **You're on Raycast Free.** The official MCP server is included with Pro only ($10/month). RayBridge is free and MIT.
- **You want to inspect or extend how bridging works** — the shim layer here is readable and hackable.
- **You're on Windows and want the port notes** — see [WINDOWS_STATUS.md](WINDOWS_STATUS.md) for exactly what works and what needs a token workaround.

This is a community fork of [jlokos/raybridge](https://github.com/jlokos/raybridge) with a Windows port. It's maintained, not archived.

## Platform support

| Platform | Status | Notes |
|---|---|---|
| macOS | Works (upstream) | Full support, including OAuth tokens read from Raycast's encrypted DB |
| Windows | Partial MVP | Discovery, storage, clipboard and app listing work. OAuth extensions need a token in `preferences.json`. See [WINDOWS_STATUS.md](WINDOWS_STATUS.md) |

## How it works

1. Scans `~/.config/raycast/extensions/` for installed extensions with `tools` definitions
2. Loads OAuth tokens from Raycast's encrypted SQLite database
3. Registers tools as MCP tools accessible to any MCP client

Extensions that use Raycast UI APIs (`List`, `Detail`, `Form`, etc.) are supported — the UI components are shimmed to no-ops so the underlying tool logic can execute headlessly. Extensions whose tools perform background work (API calls, data lookups, transformations) work best.

## Setup from zero

Ten minutes, no prior knowledge assumed. Works on Windows 10/11 and macOS. Each step ends with something you can actually check — if the check fails, jump to [Troubleshooting](#troubleshooting).

### What you need first

| Thing | Why | Where |
|---|---|---|
| [Raycast](https://raycast.com) with at least one AI extension installed | That's what RayBridge exposes | raycast.com |
| [Bun](https://bun.sh) | RayBridge runs on Bun, not Node | step 1 |
| An MCP client | Something that consumes the tools | Claude Desktop, Claude Code, Cursor, or VS Code |

### Step 1 — Install Bun

**Windows** (PowerShell):

```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

Close that terminal and open a new one (the installer adds Bun to your PATH), then check it:

```powershell
bun --version
```

**macOS / Linux**:

```bash
curl -fsSL https://bun.sh/install | bash
bun --version
```

You should see a version number like `1.4.2`. If you get `bun: command not found`, the terminal still has the old PATH — close it completely and reopen.

### Step 2 — Get the code

```bash
git clone https://github.com/TechedWind707/RayBridge-For-Windows.git
cd RayBridge-For-Windows
```

No git? Download the ZIP from the repo page and extract it, then open a terminal in that folder.

### Step 3 — Install dependencies

```bash
bun install
```

Takes about 10 seconds. It creates `bun.lock` and `node_modules/`.

### Step 4 — Confirm it can see your extensions

This is the single most useful command in the project:

```bash
bun run list
```

Real output on my Windows machine:

```
Extensions dir: C:\Users\spiri\.config\raycast\extensions
Found 34 extensions with AI tools

ok               anytype                 12 tools
ok               color-picker             7 tools
needs token      google-calendar         25 tools
mac-only parts   github                  20 tools
...
```

Read the status column:

| Status | Meaning |
|---|---|
| `ok` | Ready to use right now |
| `needs token` | The extension signs in through Raycast's own OAuth, which RayBridge can't read on Windows. Add your own token in [step 6](#step-6--add-tokens-for-extensions-that-need-them) |
| `mac-only parts` | Some of the extension's tools use macOS-only APIs. The rest still work |

**If it says `Found 0 extensions`**, Raycast's folder isn't where RayBridge expects. Check it exists:

```powershell
# Windows
dir $env:USERPROFILE\.config\raycast\extensions
```

```bash
# macOS
ls ~/.config/raycast/extensions
```

Windows Raycast installs extensions into `~/.config/raycast/extensions`. If yours lives somewhere else, open an issue with the path and I'll add it.

### Step 5 — Choose what you expose

```bash
bun run config
```

An interactive list of every extension and tool. Space toggles, arrows move, `s` saves to `~/.config/raybridge/tools.json`. Everything is enabled by default (blocklist mode) — most people can skip this step entirely and come back when something feels noisy. Twenty-five tools from Google Calendar showing up in your agent's context is exactly the kind of thing you'll want to trim later.

### Step 6 — Add tokens for extensions that need them

Create this file:

- **Windows:** `%USERPROFILE%\.config\raybridge\preferences.json`
- **macOS / Linux:** `~/.config/raybridge/preferences.json`

```json
{
  "github": { "accessToken": "ghp_your_personal_access_token" },
  "slack":  { "accessToken": "xoxb-your-token" }
}
```

Keys are the extension's `name` field. `accessToken`, `personalAccessToken`, or `token` all work. It reloads automatically when you save — no restart.

Where to get the tokens:

- **GitHub** — a fine-grained personal access token (Settings → Developer settings → Tokens).
- **Slack** — a user token from your own app at `api.slack.com/apps`.
- **Zoom** — a server-to-server OAuth token.
- **Google** — stopgap only. Google's tokens expire hourly, so favour a personal OAuth client if you need it long-term.

On **macOS** you usually don't need this file at all: RayBridge reads tokens straight out of Raycast's encrypted database. That path needs the `sqlcipher` CLI — `brew install sqlcipher`. Windows has no equivalent read path (Raycast's encrypted store is private app data), which is why the token file above is the Windows route.

### Step 7 — Connect your MCP client

Pick the client you actually use. The pattern is the same for all of them: run `bun` with the absolute path to `src/index.ts`.

**Claude Desktop** — edit this file:

- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "raybridge": {
      "command": "C:/Users/YOU/.bun/bin/bun.exe",
      "args": ["run", "C:/Users/YOU/code/RayBridge-For-Windows/src/index.ts"]
    }
  }
}
```

Claude Desktop ignores a working directory, so both paths must be absolute — and on Windows it's safest to point at `bun.exe` directly, because GUI apps don't always inherit your PATH. Then **fully quit** Claude Desktop (tray icon → Quit, not just close the window) and reopen it.

**Claude Code** — either run:

```bash
claude mcp add raybridge -- bun run /absolute/path/to/RayBridge-For-Windows/src/index.ts
```

or edit `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "raybridge": {
      "command": "bun",
      "args": ["run", "src/index.ts"],
      "cwd": "/absolute/path/to/RayBridge-For-Windows"
    }
  }
}
```

**Cursor** — `~/.cursor/mcp.json`, same shape as Claude Code (with `cwd`):

```json
{
  "mcpServers": {
    "raybridge": {
      "command": "bun",
      "args": ["run", "src/index.ts"],
      "cwd": "/absolute/path/to/RayBridge-For-Windows"
    }
  }
}
```

**VS Code / Copilot** — `.vscode/mcp.json` in any workspace (note `servers`, not `mcpServers`):

```json
{
  "servers": {
    "raybridge": {
      "type": "stdio",
      "command": "bun",
      "args": ["run", "/absolute/path/to/RayBridge-For-Windows/src/index.ts"]
    }
  }
}
```

### Step 8 — Prove it works

Two checks, one fast and one real.

**Fast check** — run the server by hand and hit its health endpoint:

```bash
bun run src/index.ts --http --port 3111
```

In a second terminal:

```bash
curl http://127.0.0.1:3111/health
```

```json
{"status":"ok","sessions":0,"extensions":33,"tools":33}
```

`status: ok` and a non-zero extension count means discovery worked. Stop the server with `Ctrl+C`.

**Real check** — go to your client and ask it something that needs an extension, e.g.

> "Use the raybridge tool to list my todo-list items."

The agent should name the extension and the tool (`{"tool_name": "...", "input": {}}`) and come back with actual data instead of an error.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `bun: command not found` | PATH not reloaded after install | Close and reopen the terminal; on Windows confirm `%USERPROFILE%\.bun\bin` is on PATH |
| `Found 0 extensions` | Wrong extensions folder, or Raycast has no AI-tool extensions installed | See step 4; install at least one extension in Raycast first |
| Client shows the server as `failed` / `connection closed` | Wrong path in `args`, or `bun` isn't visible to a GUI app | Use the absolute `bun.exe` path (Claude Desktop section above) |
| Tools appear, but calls fail with a token error | Extension uses Raycast's own OAuth | Add your own token in `preferences.json` (step 6) |
| Tools appear, but the extension "does nothing" | It's a UI-only extension — the tool only renders a List/Form | Check `WINDOWS_STATUS.md`; UI components are shimmed to no-ops by design |
| Everything worked, then broke after a Raycast update | Extension layout changed | Re-run `bun run list`, then `git pull` |

### Optional: HTTP transport

For agents on another machine, or when a client only speaks HTTP, run the server as a service instead of stdio.

**Start the server:**

```bash
# Default: http://0.0.0.0:3000
bun run start:http

# Custom host/port
MCP_PORT=8080 MCP_HOST=0.0.0.0 bun run start:http

# With API key authentication
MCP_API_KEY=your-secret-key bun run start:http

# CLI flags also work
bun run src/index.ts --http --port 8080 --host 0.0.0.0
```

**Endpoints:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check (no auth required) |
| `/mcp` | POST | MCP requests (requires auth if `MCP_API_KEY` set) |
| `/mcp` | DELETE | Terminate session |

**Authentication:**

When `MCP_API_KEY` is set, requests to `/mcp` must include a Bearer token (per MCP spec):
```
Authorization: Bearer your-secret-key
```

**Example session:**

```bash
# 1. Initialize session (capture session ID from response header)
curl -X POST http://127.0.0.1:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer your-secret-key" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{
    "protocolVersion":"2024-11-05",
    "capabilities":{},
    "clientInfo":{"name":"my-client","version":"1.0"}
  }}'
# Response includes: mcp-session-id header

# 2. List available tools
curl -X POST http://127.0.0.1:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer your-secret-key" \
  -H "mcp-session-id: <session-id-from-step-1>" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# 3. Call a tool
curl -X POST http://127.0.0.1:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer your-secret-key" \
  -H "mcp-session-id: <session-id-from-step-1>" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{
    "name":"web",
    "arguments":{"tool_name":"read_page","input":{"url":"https://example.com"}}
  }}'
```

Sessions auto-expire after 30 minutes of inactivity.

## CLI

RayBridge includes a CLI for managing which extensions and tools are exposed:

```bash
bun link                    # Register the raybridge command (one-time setup)

raybridge                   # Launch interactive TUI
raybridge config            # Launch interactive TUI
raybridge list              # List all extensions and their status
raybridge help              # Show help
```

The TUI allows you to:
- Toggle extensions on/off
- Expand extensions to toggle individual tools
- Switch between blocklist mode (all enabled by default) and allowlist mode
- Save configuration to `~/.config/raybridge/tools.json`

## Configuration

### Tools configuration

Control which extensions and tools are exposed via `~/.config/raybridge/tools.json`:

```json
{
  "mode": "blocklist",
  "extensions": {
    "extension-name": {
      "enabled": false
    },
    "another-extension": {
      "enabled": true,
      "tools": ["specific-tool-1", "specific-tool-2"]
    }
  }
}
```

- **blocklist mode** (default): All extensions enabled unless explicitly disabled
- **allowlist mode**: All extensions disabled unless explicitly enabled

### Extension preferences

Extensions that require configuration (API keys, personal access tokens, etc.) read from:

```
~/.config/raybridge/preferences.json
```

```json
{
  "extension-name": {
    "personalAccessToken": "your-token",
    "apiKey": "your-key"
  }
}
```

The extension name matches the `name` field in the extension's `package.json`.

## Architecture

```
src/
├── index.ts       # MCP server, tool registration, request dispatch
├── http-server.ts # HTTP transport with session management
├── cli.ts         # CLI entry point (config, list, help commands)
├── tui.tsx        # Interactive TUI for extension configuration
├── config.ts      # Tools configuration (blocklist/allowlist)
├── discovery.ts   # Scans ~/.config/raycast/extensions/ for tool definitions
├── loader.ts      # Executes local tools with Raycast API shims
├── shims.ts       # Fake @raycast/api, react, react/jsx-runtime modules
├── auth.ts        # Keychain access, SQLcipher DB decryption, OAuth tokens
└── watcher.ts     # Watches extension directories for changes, triggers reloads
```

### Tool discovery

Local extensions are discovered from `~/.config/raycast/extensions/`. Each extension's `package.json` must have a `tools` array defining available tools with names, descriptions, and input schemas. Compiled tool code lives at `tools/{toolName}.js` within each extension directory.

When duplicates exist (same extension name in multiple directories), the most recently modified version wins.

### Tool execution

Tools are loaded by installing Raycast API shims into Node's module system, then requiring the tool's compiled JS file and calling its default export with the provided input.

### Raycast API shims

The following `@raycast/api` features are shimmed:

| Feature | Behavior |
|---|---|
| `OAuth.PKCEClient` | Returns tokens from Raycast's encrypted DB |
| `getPreferenceValues()` | Returns values from `preferences.json` |
| `environment` | Provides extension name, paths, version info |
| `Cache` | In-memory key-value store |
| `showToast`, `showHUD` | No-op (logs to stderr in some cases) |
| `open`, `closeMainWindow`, `popToRoot` | No-op |
| `confirmAlert` | Returns `undefined` |
| UI components (`List`, `Detail`, `Form`, etc.) | Return `null` |
| `LocalStorage` | No-op |
| `Clipboard` | No-op |

React and JSX runtime are also shimmed with minimal mocks (`createElement` → `null`, hooks are no-ops).

### Authentication

**macOS:** OAuth tokens are read from Raycast's encrypted SQLite database at:

```
~/Library/Application Support/com.raycast.macos/raycast-enc.sqlite
```

The database key is retrieved from macOS Keychain and derived with a salt via SHA256. Tokens are extracted per-extension and provided to tools through the `OAuth.PKCEClient` shim.

**Windows:** Raycast's encrypted database isn't read (it's private app storage, not a public API). Instead you supply your own token per extension in `~/.config/raybridge/preferences.json`:

```json
{
  "github": { "accessToken": "ghp_your_personal_access_token" },
  "slack":  { "accessToken": "xoxb-your-token" }
}
```

`accessToken`, `personalAccessToken`, or `token` all work as the key. This covers any API that accepts a plain bearer token — GitHub PATs, Slack user tokens, Zoom server-to-server tokens. Google tokens expire hourly, so that one stays a stopgap. Full detail in [WINDOWS_STATUS.md](WINDOWS_STATUS.md).

## MCP tool schema

Extensions are grouped — each extension becomes one MCP tool. The input schema follows this pattern:

```json
{
  "tool_name": "which-tool-to-run",
  "input": { "param": "value" }
}
```

Tool descriptions include per-tool documentation, parameter details, and any extension-wide AI instructions from the extension's `ai.instructions` field.

## Limitations

- **No interactive UI** — extensions that depend on rendering Lists, Forms, or other visual components to the user won't behave meaningfully
- **No persistent LocalStorage** — shimmed as no-op on macOS; file-backed on Windows (`~/.config/raybridge/storage/`). Either way, state added inside the Raycast app isn't shared
- **OAuth tokens are not refreshed** — expired tokens will cause failures until Raycast refreshes them
- **Platform gaps** — macOS is the fully supported path (encrypted-DB token reads, Keychain). Windows is a working MVP: on my machine it discovers 34 extensions and 184 tools, of which 23 extensions work out of the box, 6 need your own token, and 5 have macOS-only parts. Some macOS-only extensions (AppleScript-based, `/Applications` scanners) don't work on Windows by design
- **Superseded on Pro** — if you have Raycast Pro, the official [Raycast MCP server](https://manual.raycast.com/ai/model-context-protocol#raycast-mcp-server) is native, supported, and better. This project exists for the free tier and for anyone who wants to see how the bridging works

## Support this project

RayBridge is free and always will be (MIT). If it saved you a subscription, the one way to support it is signing up for Raycast through my referral link:

**→ [raycast.com/?via=mazidavid](https://raycast.com/?via=mazidavid)**

That's a referral link — it costs you nothing and I may earn a commission if you subscribe. Not interested? Then just use the free tier and enjoy the repo. Both are fine.

## Credits

Forked from [jlokos/raybridge](https://github.com/jlokos/raybridge) by [Justin Lokos](https://github.com/jlokos). Windows port and maintenance by [David Nsofor (TechedWind707)](https://github.com/TechedWind707).
