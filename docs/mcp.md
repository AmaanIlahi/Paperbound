# Use Paperbound from Claude Code (local MCP server)

`paperbound/mcp_server.py` gives an AI client on your computer four tools: `upload_document`, `get_extraction`,
`list_deadlines` and `list_proposed_actions`. It runs over stdio only. No tool can approve or run an action: you do that
in the app.

## Setup

First follow "Run it locally" in the [README](../README.md). Replace `C:\path\to\Paperbound` with your own folder.

1. Install the SDK:
   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements-mcp.txt
   ```
2. Set `SESSION_SECRET` in `.env`, to a different value from production.
3. Start the local app without a worker, and open http://127.0.0.1:8000/:
   ```powershell
   $env:PAPERBOUND_WORKER = "0"
   .\.venv\Scripts\python.exe -m uvicorn paperbound.api.main:app
   ```
4. In the browser's developer tools, open Application > Cookies > `http://127.0.0.1:8000`, copy the value of
   `pb_session`, and add it to `.env`:
   ```
   PAPERBOUND_MCP_SESSION=<the cookie value>
   ```
   The browser drops this cookie after 7 days. Copy the new one then, or you will not see new MCP uploads in the app.
5. Add the server to Claude Code, from the folder you will use it in:
   ```powershell
   cmd /c "claude mcp add --env PYTHONPATH=C:\path\to\Paperbound --transport stdio paperbound -- C:\path\to\Paperbound\.venv\Scripts\python.exe -m paperbound.mcp_server"
   claude mcp list
   ```
   `cmd /c` is needed because PowerShell can drop the bare `--`, and Claude Code then fails with `unknown option '-m'`.

## Example

In Claude Code:

> Upload C:\path\to\Paperbound\fixtures\demo\insurance_certificate.pdf to Paperbound, wait for it to finish, then
> show me its fields and deadlines.

Claude calls `upload_document`, polls `get_extraction`, then calls `list_deadlines`. For this certificate the deadlines are
the two policy expirations, 2027-01-15 and 2027-03-01. To approve what it proposed, open
`http://127.0.0.1:8000/#run=<run_id>` in the same browser.

## Good to know

- A flagged field comes back with `value: null` and its reading in `unverified_value`.
- The server does not process jobs. A running Paperbound app on the same database does, normally the deployed one, using
  its daily budget. If none is running, the status stays `queued`; start the local app without `PAPERBOUND_WORKER=0`,
  which also picks up any other queued upload.
- All MCP uploads share one limit of 5 an hour. Uploading the same file again starts, and pays for, a new run.
- The database rows expire after 24 hours, but the copy of the PDF in your local `storage/` folder stays until you delete it.
- Claude Code also has a shell. If it can read `.env`, it could call the app's approve endpoint without these tools. Add
  `"permissions": {"deny": ["Read(./.env)"]}` to `.claude/settings.json` in the repo. This blocks its file tools and
  commands such as `cat .env`, not every possible command.

Design: [architecture.md, section 7b](architecture.md).
