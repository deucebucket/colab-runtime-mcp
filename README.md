# colab-runtime-mcp

An MCP server for driving Google Colab GPU runtimes from any AI coding agent — **browserless**, and resilient enough to run long unattended training jobs without the kernel connection dropping.

This is a fork of [`SebastianGilPinzon/colab-mcp`](https://github.com/SebastianGilPinzon/colab-mcp) (itself a fork of the official [`googlecolab/colab-mcp`](https://github.com/googlecolab/colab-mcp)). It keeps that fork's fixes — tools visible at startup, programmatic `change_runtime` GPU control, and stale-server cleanup — and adds a **resilience layer for long-running jobs**: long cells no longer time out and tear down the connection, the kernel WebSocket gets keepalive plus auto-reconnect, and a dropped VM is detected instead of being silently reported as "still running." See [Long-running jobs](#long-running-jobs-what-this-fork-adds).

## Why This Fork?

The official `googlecolab/colab-mcp` has two major issues:

1. **Invisible tools** ([#54](https://github.com/googlecolab/colab-mcp/discussions/54), [#67](https://github.com/googlecolab/colab-mcp/discussions/67)) — Only `open_colab_browser_connection` appears in most MCP clients. The 4 notebook tools (add_code_cell, execute_cell, etc.) are hidden until a browser connects, because the server relies on `notifications/tools/list_changed` which many clients don't support (OpenAI Codex, some Claude Code versions, Kiro IDE).

2. **No programmatic GPU control** — Google [removed](https://github.com/googlecolab/colab-mcp/discussions/41) the `--enable-runtime` feature entirely. You can't assign a GPU without manually clicking in the browser.

This fork fixes both. All 6 tools appear immediately, and you can assign T4/L4/A100 GPUs with a single tool call.

## What's Different

| Feature | Official | This Fork |
|---------|----------|-----------|
| Notebook tools visible at startup | No (needs browser + list_changed) | Yes (pre-registered, works with any client) |
| `change_runtime` tool (GPU control) | Removed | Working via OAuth |
| OAuth token caching | N/A | Yes (authorize once, cached forever) |
| Windows compatibility | Port 53919 blocked | Fixed (port 8085) |
| ColabClient initialization | N/A | Fixed (Prod() env argument) |
| Stale-server detection / cleanup | None — silent "Disconnected" | `--list-running` + `--kill-stale`, registry pruning on startup |

## Long-running jobs (what this fork adds)

The base fork makes `change_runtime` / `execute_cell` work browserlessly. Running a real multi-hour training job surfaced three more ways a long cell still dies — all fixed here:

| Problem | Cause | Fix |
|---------|-------|-----|
| `execute_cell` "timed out after N retries", cell killed | The MCP client's per-call timeout (commonly 60s) expires on a long cell; the stdio retry loop then closes the transport | `execute_cell` returns a non-error "still running" status within seconds and lets the cell keep executing — well under any client timeout, so nothing tears the connection down |
| "Connection is already closed" mid-run | `jupyter-kernel-client` defaults to `reconnect_interval=0` (auto-reconnect off); a dropped data-plane socket is never recovered | The kernel is created with `ping_interval=20` and `reconnect_interval=5`, so the socket is kept alive and reconnects on a drop |
| A reclaimed VM reported as healthy ("still running" forever) | A timeout cannot tell "cell still running" from "socket dead" | A liveness probe (`is_alive()`) disambiguates the two; a dead runtime is marked dead so the next `change_runtime` reconnects instead of refusing |
| Re-calling `change_runtime` kills a running cell | Re-entry tore down the kernel unconditionally | A reuse-if-alive guard keeps an existing live kernel instead of shutting it down |

### Pattern for unattended runs

Because `execute_cell` now returns immediately on a long cell, drive long jobs like this:

1. Put the work in one foreground cell (a blocking training loop or `subprocess.run`). Running it keeps the VM busy, which prevents Colab's idle reclamation.
2. Have the cell write progress somewhere external — e.g. a heartbeat file pushed to storage every ~30s — and monitor *that*, not the kernel. `execute_cell` returning "still running" is expected and harmless.
3. For multi-hour jobs, checkpoint to durable storage on a timer and relaunch to resume.

Keepalive defeats *idle* disconnects; it does not override Colab's hard session limits or GPU preemption. For a guaranteed multi-hour GPU, a dedicated host or Colab Enterprise (configurable idle shutdown) is the only sure answer.

## Available Tools

| Tool | Requires Browser | Requires OAuth | Description |
|------|:---:|:---:|-------------|
| `change_runtime` | | Yes | Assign GPU: T4, L4, A100, or NONE |
| `open_colab_browser_connection` | Yes | | Connect to a Colab notebook in your browser |
| `add_code_cell` | Yes | | Add a code cell to the notebook |
| `add_text_cell` | Yes | | Add a markdown cell |
| `execute_cell` | Yes | | Run a cell |
| `update_cell` | Yes | | Edit an existing cell |

## Quick Start (Without OAuth)

If you just want the notebook tools (no `change_runtime`):

### 1. Install uv

```bash
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Mac/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Important:** Do NOT use `pip install uv` — that version lacks required features.

### 2. Clone this repo

```bash
git clone https://github.com/SebastianGilPinzon/colab-mcp.git
```

### 3. Configure your MCP client

Add to your `.mcp.json` (Claude Code, Cursor, etc.):

```json
{
  "mcpServers": {
    "colab-proxy-mcp": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/colab-mcp", "colab-mcp"],
      "timeout": 30000
    }
  }
}
```

### 4. Use it

1. Restart your editor / reload window
2. All 5 tools should appear immediately
3. Call `open_colab_browser_connection` — a Colab notebook opens in your browser
4. Use `add_code_cell`, `execute_cell`, etc. to control the notebook

---

## Full Setup (With OAuth + GPU Control)

This enables the `change_runtime` tool, which lets your agent assign GPUs without you touching the browser.

### 1. Create OAuth Credentials

You need a Google Cloud project with OAuth configured. This is a one-time setup (~5 minutes):

1. **Create a GCP project** (or use an existing one):
   ```bash
   gcloud projects create colab-mcp-oauth --name="Colab MCP OAuth"
   ```

2. **Configure OAuth consent screen:**
   - Go to [OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent)
   - Select "External" > Create
   - App name: `Colab MCP`, add your email as support + developer contact
   - Save through all steps

3. **Add yourself as test user:**
   - On the consent screen page > "Test users" > Add your Google email

4. **Create OAuth client ID:**
   - Go to [Credentials](https://console.cloud.google.com/apis/credentials)
   - Create Credentials > OAuth client ID > Desktop app
   - Download the JSON file
   - Save it somewhere safe (e.g., `~/.config/colab-oauth.json`)

> **Note:** OAuth Client IDs can only be created via the Cloud Console web UI. There is no CLI or API for this.

### 2. Configure MCP with OAuth

```json
{
  "mcpServers": {
    "colab-proxy-mcp": {
      "command": "uv",
      "args": [
        "run", "--directory", "/path/to/colab-mcp",
        "colab-mcp",
        "--client-oauth-config", "/path/to/colab-oauth.json"
      ],
      "timeout": 30000
    }
  }
}
```

### 3. Authorize (first time only)

The first time the server starts, it opens your browser for Google OAuth consent. Sign in, click Allow, done. The token is cached at `~/.colab-mcp-auth-token.json` and auto-refreshes — you won't be asked again.

### 4. Use it

```
Agent: change_runtime(accelerator="T4")
> Runtime changed to T4. Endpoint: gpu-t4-s-xxx

Agent: open_colab_browser_connection()
> Connected. Available tools: add_code_cell, execute_cell, ...

Agent: add_code_cell(code="!nvidia-smi")
Agent: execute_cell(cellIndex=0)
> Tesla T4, 15GB memory...
```

---

## CLI Reference

Once installed (via `uv run` or `uvx git+https://github.com/SebastianGilPinzon/colab-mcp`), the `colab-mcp` command supports these flags:

| Flag | Description |
|------|-------------|
| _(none)_ | Start the MCP server (default — reads/writes JSON-RPC on stdin/stdout) |
| `-l DIR`, `--log DIR` | Write logs to `DIR`. Defaults to a temp dir under `%TEMP%` / `$TMPDIR` |
| `-p`, `--enable-proxy` | Enable the runtime proxy that exposes browser-based notebook tools. On by default |
| `--client-oauth-config PATH` | Path to OAuth client-secrets JSON. Enables the `change_runtime` tool for programmatic GPU assignment |
| `--list-running` | Print every currently-running `colab-mcp` server (pid, port, host, start time) and exit. Useful when "Disconnected from the local Colab MCP server" appears |
| `--kill-stale` | Terminate every running `colab-mcp` server, clear its registry entry, and exit. Use this from a regular shell (NOT from inside Claude Code) before starting a fresh session |

The server maintains a tiny registry at `%LOCALAPPDATA%\colab-mcp\registry.json` (Windows) or `~/.colab-mcp/registry.json` (macOS/Linux). Each running instance writes a `{pid, port, host, started_at}` entry on startup and removes it on clean shutdown. Stale entries from crashed processes are pruned automatically the next time `colab-mcp` starts.

## Troubleshooting

### Tools don't appear after setup
- Make sure you're using this fork, not the official repo
- Only define `colab-proxy-mcp` in ONE `.mcp.json` file (not both global and project — dual definitions spawn two server instances and one dies silently)
- Restart your editor after changing `.mcp.json`

### `change_runtime` returns "Runtime API not initialized"
- Check that `--client-oauth-config` is in your `.mcp.json` args
- Check that the OAuth JSON file exists at the specified path
- Look at the server logs for the specific error:
  ```bash
  # Find the latest log
  ls -t $TMPDIR/colab-mcp-logs-*/colab-mcp.*.log | head -1 | xargs cat
  ```
- A healthy log shows: `INFO:Colab API client ready`
- If you see `WARNING:Failed to initialize Colab API client`, check the error message

### Windows: Port blocked error (WinError 10013)
Already fixed in this fork (changed to port 8085). If you still hit it, edit `src/colab_mcp/auth.py` and change `OAUTH_SERVER_PORT` to any open port.

### OAuth says "Access denied"
Add your Google email as a test user in Cloud Console > OAuth consent screen > Test users.

### Browser opens but connection times out
Make sure you have a Colab notebook open in the browser tab that opened. Click "Connect" if prompted.

### "Disconnected from the local Colab MCP server" (orphaned servers)

If a Colab tab in your browser shows **"Disconnected from the local Colab MCP server"** and re-clicking *Connect* doesn't help, the cause is almost always one or more **orphaned colab-mcp processes** from previous Claude Code sessions. Each instance picks a random ephemeral port, but your Colab tab only remembers the port from the URL fragment used when it first opened — when that server dies (or you spawn a new Claude Code session with a new server on a different port), the tab keeps trying to reach a dead address.

This fork ships with built-in diagnostics. Run any of these from a **regular shell** (not from inside Claude Code, which is itself running an MCP instance):

```bash
# Show every colab-mcp server currently registered as running
uv run --directory /path/to/colab-mcp colab-mcp --list-running

# Terminate orphaned colab-mcp servers, then exit
uv run --directory /path/to/colab-mcp colab-mcp --kill-stale
```

The server writes a small registry file at `%LOCALAPPDATA%\colab-mcp\registry.json` (Windows) or `~/.colab-mcp/registry.json` (macOS/Linux) listing pid + port for each running instance. On every startup it prunes dead entries automatically, and on clean shutdown it removes its own. If `open_colab_browser_connection` times out from inside Claude Code, the new error message also includes the ports + pids of any peer servers so you can identify which one your browser tab is actually pointed at.

After cleaning up, re-run `open_colab_browser_connection` — it will open a fresh Colab tab pointed at the current (only) server's port + token.

Fixes [upstream issue #84](https://github.com/googlecolab/colab-mcp/discussions/84).

---

## Compatibility

Tested with:
- Claude Code (VS Code extension + CLI)
- Should work with any MCP client that supports the standard tool protocol (Cursor, Windsurf, Codex, etc.)

Supported platforms:
- Windows 10/11
- macOS
- Linux

---

## Fork chain and changes

```
googlecolab/colab-mcp  ->  SebastianGilPinzon/colab-mcp  ->  deucebucket/colab-runtime-mcp
   (official)               (browserless runtime mode)        (long-job resilience)
```

From `SebastianGilPinzon/colab-mcp` (browserless runtime mode + fixes the official repo lacks):

- Register all notebook tools directly on the FastMCP server at startup (fixes invisible tools)
- Add the `change_runtime` tool with OAuth for programmatic GPU assignment
- Fix `ColabClient` initialization (missing `Prod()` env arg) + change OAuth port to 8085 for Windows
- Match real Colab API signatures (language param, cellId, run_code_cell)
- Stale-server detection: process registry + `--list-running` / `--kill-stale` + clearer timeout diagnostics — fixes [upstream #84](https://github.com/googlecolab/colab-mcp/discussions/84)

Added in this fork (`deucebucket/colab-runtime-mcp`) — the [long-running-job resilience](#long-running-jobs-what-this-fork-adds) layer:

- `execute_cell` returns "still running" promptly on a long cell instead of blocking until the client times out and tears down the connection
- Kernel WebSocket keepalive (`ping_interval`) + auto-reconnect (`reconnect_interval`), which `jupyter-kernel-client` leaves off by default
- Liveness probe so a reclaimed VM is detected instead of reported as healthy, with a reattach-safe teardown
- Reuse-if-alive guard so re-calling `change_runtime` doesn't shut down a running cell

Google [does not accept external contributions](https://github.com/googlecolab/colab-mcp/blob/main/CONTRIBUTING.md) to the official repo. The resilience changes are offered upstream to `SebastianGilPinzon/colab-mcp`; this repo carries them in the meantime.

---

## License

Apache 2.0 (same as upstream)
