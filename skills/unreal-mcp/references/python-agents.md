# Python with Unreal MCP

Use this for Python in a running editor. The offline workflow reader runs in the client and cannot provide the editor's `unreal` module.

## Find the available tools

Confirm the editor instance and project. Check Unreal MCP, Python Editor Script Plugin and the toolset provider before diagnosing a missing tool. Inspect the connection's schemas using [discovery](../SKILL.md). Use the registered names, even when a client wraps or shortens them.

| Engine inspected | What to look for |
| --- | --- |
| UE 5.8.4 · CL 58902052 | The bundled EditorToolset lacks this Python runner. Inspect `describe_toolset` for project tools. A different provider may accept different inputs or return different results. |
| UE 5.9.0 · CL 61469031 | Find `editor_toolset.toolsets.python_scripting.PythonScriptingTools` with `list_toolsets`. Use `describe_toolsets` with schemas or `describe_tools` on qualified names. |

In 5.9.0 call `read_me` once per conversation before running scripts. Look up a symbol with `search_symbols` (try `pattern` = `get_engine_version`) and pass the returned `qualified_name` as `name` to `get_symbol`. Epic also mentions `grep_stubs`. Use it only if advertised. The inspected 5.9.0 toolset exposes only `read_me`, `search_symbols`, `get_symbol` and `execute_python`.

## Run a read-only check

`execute_python` has **Execute** access and runs unsandboxed. Prefer an existing read tool for a single query. Review scripts and nested calls for writes, saves and compilation. Keep each operation within the user's authorization.

For the 5.9.0 tool, pass this object as the MCP dispatcher's `arguments` (or directly to a native handle). The `script` field is a code block.

```json
{"script":{"language":"Python","content":"unreal.SystemLibrary.get_engine_version()"}}
```

Expect the editor's build string. Each call starts with a fresh namespace containing `unreal`, `asyncio` and `call_tool`. Keep imports at script level. Nested imports and `from module import *` fail preflight with a line number. End with a non-None expression to return a value. A final `await` returns the resolved value. A trailing assignment or `print()` leaves no result. Look for printed text in **Output Log → LogPython**.

Inside a script, use the full registered name and keyword arguments. For example, after discovering the tool above, the following script returns the API signature.

```python
await call_tool(
    "editor_toolset.toolsets.python_scripting.PythonScriptingTools.get_symbol",
    name="SystemLibrary.get_engine_version",
)
```

This helper returns the inner value directly. Reading an undeclared output field raises `KeyError` even via `.get()`. Recheck the schema and the fields listed in the error. Keep inspection, screenshots and diagnostics separate. For approved repeated edits, group related work in a short script, yield between expensive steps with `await asyncio.sleep(0)`, and verify a small result before continuing. Do not assume an awaited script has one undo transaction.

## Extend the editor

- For a reusable operation, [write a Python toolset](../../create-toolset/SKILL.md#python-specifics). Match the decorator, registration and test runner to the editor version.
- For instructions about when and how to use tools, [author an Agent Skill](../../unreal-skill/SKILL.md#python-skills). Import the decorated class at startup, then check `ListSkills` and `GetSkills`.

[Using Python with AI Agents · Epic Games](https://dev.epicgames.com/documentation/unreal-engine/using-python-with-ai-agents-in-unreal-engine) · Local implementation in `Engine/Plugins/Experimental/Toolsets/EditorToolset/Content/Python/editor_toolset/toolsets/python_scripting.py` (5.9.0).
