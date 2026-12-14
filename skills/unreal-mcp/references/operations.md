# Operations: Console Commands, Settings, Recovery

Read this when something is misbehaving with the MCP server (tools missing, port collision, stale tool registry), or when you need a non-default configuration.

## Console commands

Run these from the Unreal Editor console (`~`).

| Command                                              | Use it for                                                                                               |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| `ModelContextProtocol.StartServer [port]`            | Start the MCP server. Pass a port to override the default (e.g. when 8000 is in use).                    |
| `ModelContextProtocol.StopServer`                    | Stop the server. Useful if the registry is in a bad state and you want a clean restart.                  |
| `ModelContextProtocol.RefreshTools`                  | Re-register every toolset. Run this after the user enables a new toolset plugin.                         |
| `ModelContextProtocol.GenerateClientConfig <client>` | Regenerate the per-client config file. Args: `ClaudeCode`, `Cursor`, `VSCode`, `Gemini`, `Codex`, `All`. DeepSeek Harness does not read these files; the `dsh-unreal-engine-skills` plugin connects directly. |

## Tool-search mode

The MCP server's tool list has two modes, controlled by the `bEnableToolSearch` UPROPERTY on `UModelContextProtocolSettings` (default `true`):

- **Enabled (default).** Use `list_toolsets`, then the discovery tool advertised by the server. UE 5.8 exposes `describe_toolset`. UE 5.9.0 exposes `describe_toolsets` and `describe_tools`. Both use `call_tool` for dispatch.
- **Disabled.** Call each domain tool by its advertised Harness name and schema.

To change the mode, set `bEnableToolSearch` in the same per-user section as `bAutoStartServer` for the target engine (see [setup](setup.md#2-enable-auto-start)). Reconnect and inspect the advertised tools.

## Proxy recovery

With the optional proxy, the client connects to the proxy instead of directly to `unreal-mcp` (see `setup.md` step 4). The proxy keeps that client session open while it reconnects to Unreal. Do not replace it with a second direct connection during normal recovery.

- `unreal_mcp_status` reports whether the proxy holds an initialized upstream session. It does not test current reachability.
- Visible tools can come from a stored catalog. Verify live access with a read-only Unreal tool call.
- With no stored catalog and no upstream session, the proxy exposes only `unreal_mcp_status`. After recovery, it sends `notifications/tools/list_changed`.
- Clients must fetch `tools/list` again after that notification. The `@deepseek-ai/dsh-mcp-client` supervises reconnects and re-syncs the tool registry; if a stale catalog persists, restart the Harness (or toggle the `unreal-mcp` row) to force a fresh generation.
- Killing the proxy closes the client's stdio connection. `Transport closed` then needs client reconnection; starting an unrelated proxy process cannot repair that connection. Ask before stopping active proxies.

If calls still fail, check the editor's MCP startup log, the configured endpoint, and proxy stderr. With multiple editors, identify which process owns the configured port. A running editor alone does not prove that the proxy targets its MCP server. Follow the recorded endpoint in the `unreal-mcp` row config and the engine's `Extras/Proxy/README.md` for your build's transport limits.

## Identify the editor

Check which project the current session reaches before changing assets. On builds that provide `_meta["com.epicgames.unrealengine/instance"]` in `initialize` or `server/discover`, compare `projectDirectory` and `engineDirectory` with the intended workspace. If needed and authorized, follow [the editor Python instructions](python-agents.md). In the native 5.9 runner, put `import os` at the top and end with `os.getpid()` to compare the returned value with `processId`.

On older builds, identify the process listening on the configured port and check its executable and project command line. After switching endpoints, confirm the project or a known level with a read-only tool through the same Harness connection.

## Troubleshooting matrix

| Symptom                                               | What to do                                                                                                                                                                                                                                                                                                          |
|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UE 5.8 logs `Call to unknown method "server/discover"` | Harness 0.2.2-rc.5 probes for newer MCP support before falling back to `initialize`. Check the next request and a read-only tool result. A commandlet can exit with an error even after successful tool calls. Report both outcomes. |
| Unreal tools are missing, or `list_toolsets` errors | Check the `unreal-mcp` row in the Harness plugin inventory and its endpoint. Check the editor's MCP startup log. For a proxy connection, follow **Proxy recovery** above before concluding that the editor is stopped. |
| Editor logs "Failed to listen on port"                | Another process holds the default port. Change `ServerPortNumber` in the per-user `EditorPerProjectUserSettings.ini` (see `setup.md`), or pass `-ModelContextProtocolPort=<port>` on the next launch; restart the editor, and update the `unreal-mcp` row's `url` in the Harness plugin inventory. |
| A toolset you expect (e.g. `NiagaraTools`) is missing | Run `ModelContextProtocol.RefreshTools`. If still missing, the toolset's plugin may not be enabled in the `.uproject`. Check there.                                                                                                                                                                                 |
| Tool calls hang or return errors                      | Editor may be busy compiling, loading a level, or in PIE. Wait and retry. For long compiles, prefer `LiveCodingToolset.CompileLiveCoding`. It returns when the compile actually finishes.                                                                                                                           |
| Call fails with `Unknown session id ... client should reinitialize` | The editor's MCP server restarted after the Harness client connected, invalidating the HTTP session. The MCP client does not rebuild the session by itself. Toggle the `unreal-mcp` row off and on in the Harness plugin inventory to force a fresh `initialize` handshake, then retry the call. |
| `AIAssistantToolset.GetDockedContext` returns empty   | The AI assistant tab must be docked inside an asset editor (Blueprint, Material, etc.) to provide docked context. If undocked, that tool has nothing to report.                                                                                                                                                      |
| Concurrent tool calls produce conflicting results     | MCP accepts concurrent requests and handles dispatch synchronization. Serialize dependent calls and mutations that affect the same state. Use parallel calls only for independent work when the tools support safe overlap.                                                                                         |
