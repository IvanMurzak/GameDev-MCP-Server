# Tool call errors and retries

[← README](../README.md) · [Configuration](configuration.md) · [Hosting and authentication](hosting.md) · [Compatibility](compatibility.md)

What a failed tool call answers, whether the tool ran, and when a client may send it again. It applies to
the direct REST endpoint `POST /api/tools/{name}` (used by the engine CLIs, for example
`unity-mcp-cli run-tool`). On MCP `tools/call` the same failures come back as a result with
`isError: true` and the same message (an argument holding a lone UTF-16 surrogate is a JSON-RPC `-32602`
error instead).

## Delivery: the server sends a tool call once

Once a tool call has reached the engine plugin, the server never sends it again, however long the tool
runs; the only exception is a call the plugin refused before running any of it (a pending script reload),
which is sent again once the plugin is back. Before delivery, while no plugin is connected (an editor
domain reload), the server waits up to `plugin-reconnect-wait-seconds` (env
`MCP_PLUGIN_RECONNECT_WAIT_SECONDS`, default 60). `--tool-timeout` bounds the whole call; `--plugin-timeout`
is not a per-call retry interval for tool calls ([Configuration](configuration.md)).

Servers before 9.2.13 (McpPlugin.Server before 8.11.0) re-sent a tool call every `--plugin-timeout`
(10 s) up to 10 times, so a slow tool ran up to 10 times. A plugin on McpPlugin 8.11.0 or newer runs a
request id once even on such a server, but only within 5 minutes and until the editor reloads its domain:
update the server.

## HTTP status of `POST /api/tools/{name}`

The body of every error is `{"error": "<message>"}`. "Ran" means the tool's code started in the editor:
its side effects (created objects, written files) may exist, fully or partly. **Resend a call unchanged
only when it did not run**: a resend of a call that ran repeats its side effects. Treat any status the
table does not mark as "not run" as "may have run".

| Status | Meaning | Did the tool run? | Send again? |
| --- | --- | --- | --- |
| 200 | Success (a tool can also report its own failure inside a 200 body) | Yes | No |
| 400 | The server refused the request: `[invalid_params]`, `[invalid_utf16]`, `Invalid JSON body`, `Request body must be a JSON object` | No | After fixing the input |
| 400 | Any other 400: the tool returned an error result, or threw `ArgumentException` / `JsonException` | It may have | No |
| 401 | Missing or invalid Bearer token (`token` / `oauth` modes) | No | With a valid token |
| 404 | Unknown tool, or the session is pinned to a project whose editor is not connected | No | After fixing the name or connecting the project |
| 404, 409 | A hand-written tool threw `KeyNotFoundException` / `FileNotFoundException` (404) or `InvalidOperationException` (409); 409 also: `select_engine_instance` refused the selection (several matches, or a pinned session) | It may have (no, for `select_engine_instance`) | No |
| 422 | The tool ran and failed on what the request asked (code that does not compile, an operation the target cannot do). Plugins before McpPlugin 8.15.0 answer 500 instead | **Yes** | **No**: change the request |
| 500 | A fault in the tool or the plugin (an unexpected exception, a result that cannot be serialized) | Yes, or partly | No |
| 500 | `Failed to read the request body.` | No | Yes |
| 502 | The plugin connection dropped after the call was sent (`[plugin_reconnected]`, `[plugin_disconnected]`) | It may have | Only a read-only call, or after checking the editor's state |
| 503 | No plugin connected, the plugin refused the call while reloading (`[plugin_reloading]`), or it cannot serve calls now (Unity: a modal window blocks the editor) | No, unless the message says the call "was already running" | Once the editor is ready (`wait-for-ready`), unless it was already running |
| 504 | The call exceeded `--tool-timeout` (`[tool_timeout]`), or a hand-written tool threw `TimeoutException` | Yes, and it may still be running, unless the message says "It was not sent" | No: check the editor's state; raise `--tool-timeout` for long operations |

A timeout of your own HTTP client is a 504 with less information: the call may still be running.

How a tool's own failure maps to 400, 422, 500 or 503, and which plugin versions get the bracketed codes,
is defined by McpPlugin: [Tool errors and HTTP status](https://github.com/IvanMurzak/MCP-Plugin-dotnet/blob/main/docs/tool-errors.md).
