# Tool call errors and retries

[← README](../README.md) · [Configuration](configuration.md) · [Hosting and authentication](hosting.md)

What a failed tool call answers, whether the tool ran, and when a client may send it again. It applies to
the direct REST endpoint `POST /api/tools/{name}` (used by the engine CLIs, for example
`unity-mcp-cli run-tool`) and, minus the HTTP status, to MCP `tools/call`.

## Delivery: the server sends a tool call once

The server sends a tool call to the engine plugin **once and never re-sends it** after it was delivered,
however long the tool runs. It retries only before delivery: while no plugin is connected (an editor
domain reload) it waits up to `plugin-reconnect-wait-seconds`, then sends the call once.

- `--tool-timeout` (default 300 s) bounds the whole call. `--plugin-timeout` (default 10 s) does not
  apply to tool calls; it bounds catalog, prompt and resource requests, which are retried because they
  change nothing.
- The plugin also runs a given request id at most once, so even a server that re-sent a call would get the
  first run's answer.
- One exception: a call the plugin refused **before running any of it** (a pending script reload) is sent
  again by the server once the plugin is back, within `plugin-reconnect-wait-seconds`.

Servers before 9.2.13 (McpPlugin.Server before 8.11.0) re-sent a tool call every 10 s
(`--plugin-timeout`) up to 10 times, so a slow mutating tool ran up to 10 times. Update such a server.

## HTTP status of `POST /api/tools/{name}`

The body of every error is `{"error": "<message>"}`. "Ran" means the tool's code started in the editor:
its side effects (created objects, written files) may exist, fully or partly.

| Status | Meaning | Did the tool run? | Send again? |
| --- | --- | --- | --- |
| 200 | Success. A tool can also report its own failure inside a 200 body. | Yes | No |
| 400 | The request body or the arguments are invalid (`[invalid_params]`, `[invalid_utf16]`, bad JSON), **or** the tool returned an error result of its own | Not for invalid input; yes when the tool returned the error | Only after fixing the input, and only if the message says the input was refused |
| 401 | Missing or invalid Bearer token (`token` / `oauth` modes) | No | Yes, with a valid token |
| 404 | Unknown tool, or the session is pinned to a project whose editor is not connected | No | After fixing the name or connecting the project |
| 422 | The tool ran and failed on what the request asked (code that does not compile, an operation the target cannot do) | **Yes** | **No.** Change the request instead: a resend repeats every side effect |
| 500 | A fault in the tool or the plugin (an unexpected exception, a result that cannot be serialized) | Yes, or partly | No |
| 502 | The plugin connection dropped after the call was sent (`[plugin_reconnected]`, `[plugin_disconnected]`) | Unknown: it may have run | Only for read-only tools, or after checking the editor's state |
| 503 | No plugin connected, or the plugin refused the call before running it (`[plugin_reloading]`) | No | Yes, after the editor is ready (`wait-for-ready`) |
| 503 | The plugin cannot serve the call right now (Unity: a modal window blocks the editor) | Read the message: "The call did not run" or "This call was already running" | Only when the message says it did not run |
| 504 | The call exceeded `--tool-timeout` (`[tool_timeout]`) | Yes, and it may still be running, unless the message says "It was not sent" | No. Wait for the editor, check its state, raise `--tool-timeout` for long operations |

Rules for a client that wraps these calls:

- Never resend a mutating call after 200, 422, 500, 502 or 504: the editor has already seen it.
- Resend only what did not run: 401 (with a valid token), 404 (once fixed), a 503 that says it did not run,
  and a 504 that says "It was not sent".
- A timeout of your own HTTP client is a 504 with less information: the call may still be running.
- On MCP (`tools/call`) the same failures come back as a result with `isError: true` and the same message;
  the bracketed codes above are at the start of the message. A plugin older than McpPlugin 8.14.0 bypasses
  the server's call guard, so its messages carry no bracketed code (a timeout reads `Invoke 'RunCallTool':
  Timeout: ... The request was not re-sent`); the HTTP status is the same.

How a tool's own failure maps to 400, 422, 500 or 503 is defined by McpPlugin:
[Tool errors and HTTP status](https://github.com/IvanMurzak/MCP-Plugin-dotnet/blob/main/docs/tool-errors.md).
