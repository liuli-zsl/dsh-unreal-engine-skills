# dsh-unreal-engine-skills

English | [中文](README.zh.md)

Connect DeepSeek Harness to Unreal Editor to read the open level and work with actors, assets and editor toolsets.
Version **1.2.3** uses one Harness installation for UE 5.8 and 5.9. It includes an unofficial port of Epic's Claude Code skills and a version-aware lookup for engine workflows.

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) · [Epic's original plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)

[Run editor Python with AI agents](skills/unreal-mcp/references/python-agents.md). Check the engine version with a read-only script, then choose the matching toolset registration and test workflow.

## Install

Use DeepSeek Harness `>=0.2.0-rc.2 <0.3.0` and an editor build that includes Unreal MCP and the toolsets you need. [Package manifest](package.json) · [Engine versions checked](#status-and-verification-boundary)

### From the plugin market

1. Open **Discover** in `dshmarket` and install `dsh-unreal-engine-skills` by `liuli-zsl`. The market installs from the public `main` branch. [Catalog entry](https://awesome-dsh-plugin.com/p/liuli-zsl/dsh-unreal-engine-skills/)
2. Open the target Unreal project. Enable Unreal MCP and All Toolsets (or the individual toolsets you need) and restart the editor if prompted. If the MCP server is stopped, run `ModelContextProtocol.StartServer` in the editor console. [Editor setup](#editor-setup-once-per-project)
3. In Harness, ask **“Use Unreal MCP to read the name of the current level.”** Compare the returned name with the level open in that editor. [Connection checks](#verify)

Existing GitHub installs can check for updates in `dshmarket`. For installation or connection problems, contact the maintainer, `liuli-zsl`, through [GitHub Issues](https://github.com/liuli-zsl/dsh-unreal-engine-skills/issues).

### From GitHub

```sh
dsh plugin --profile web add github:liuli-zsl/dsh-unreal-engine-skills
```

The command above targets `dsh web`. On the official Desktop app, prefer the app's **Plugins**
page and enter the GitHub source there. Command-line management of `desktop` requires the command
installed by Desktop, an initialized profile, and fully quitting the app first; the npm CLI cannot
manage that profile. See the [official CLI reference](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/cli/README.md).
The bundle patch adds two loader rows: `unreal-engine-skills` (this package) and `unreal-mcp`
(`@deepseek-ai/dsh-mcp-client`).

### From a local checkout (development)

Point the Harness plugin manager's `install_bundle` at this directory, or add the directory with
`dsh plugin add`. When installed as a link to this checkout, run `pnpm install --frozen-lockfile`
here first: the host-side dependency (`@deepseek-ai/schemastery`) must be present in this
repository's `node_modules`, otherwise the plugin row silently stays inactive and none of the
skills, context injection or port form work.

## Editor setup (once per project)

The engine supplies the `ModelContextProtocol` plugin and editor toolsets. The bundle connects Harness to that server.

1. Check that Unreal MCP is enabled and enable All Toolsets (or the individual toolset plugins you need). Restart the editor if prompted.
2. In Editor Preferences, check **Model Context Protocol → Auto Start Server**. Stock UE 5.8 defaults to off. The UE 5.9.0 base configuration enables it. To start it for this session, run `ModelContextProtocol.StartServer [port]` in the editor console. The [setup guide](skills/unreal-mcp/references/setup.md) lists the `.ini` section for each version.
3. The default port is `8000`. When running multiple editors, assign a fixed port to each workspace and select the matching endpoint in Harness. See [setup](skills/unreal-mcp/references/setup.md#multiple-editors).

## Port configuration

- **Plugins page form (recommended).** Port and URL path are volatile config of the
  `unreal-engine-skills` row. Saving goes through Harness settings (`settings.mutate` →
  `configEditor.edit`); the host half then synchronizes the `unreal-mcp` row's `url` to
  `http://127.0.0.1:<port><path>` and the MCP client reconnects, without a restart. The sync runs
  both for a settings save (the Loader announces committed volatile changes) and after a plugin
  reload, and writes only when the url actually changes. It preserves current explicit settings
  (including headers, timeouts and reconnect policy), with bundle defaults for fields that have not
  been overridden (`failOnStartupError`, 300 s tool timeout, ~1 h backoff reconnect budget). On a
  Harness build that does not announce volatile updates, a saved endpoint takes effect on the next
  reload or restart.
- **Valid input.** Port must be an integer from 1 to 65535. The path must start with `/`, contain
  no spaces, backslashes, query or fragment, and use percent encoding for characters outside the
  RFC 3986 path set (for example `/mcp%20endpoint`). Both the form and host schema validate it.
- **Environment variable.** `UNREAL_MCP_URL=http://127.0.0.1:9999/mcp` set before starting
  Harness. It is process-wide (restart required) and always takes precedence over the form.
- **Custom transport guard.** If you change the `unreal-mcp` row to a stdio proxy
  (`transport: stdio` with `command`/`args`), the port sync leaves that row untouched.
- **Patch entry caveat.** In a profile patch, an entry with the same `id` *replaces* the row's
  config instead of merging. A hand-written patch must repeat `serverName` / `transport` / `url`;
  writing only `url` fails schema validation and the plugin will not activate. Prefer the form or
  the environment variable.
- The sync relies on the HMR transaction around `configEditor.edit()`: it escapes the nested
  transaction check with `hmr.executing.exit()` and runs on the HMR queue
  (`HMR transactions cannot be nested` is a design constraint, not a defect).

## Verify

With the editor running, ask the agent to read the current level. With tool search enabled it lists toolsets, reads the tool schema using the discovery tools advertised by the editor, and invokes the read-only tool through `call_tool`. UE 5.8 provides `describe_toolset`. UE 5.9.0 provides `describe_toolsets` and `describe_tools`. Confirm the level belongs to the intended project.

## Find skills for your project

Ask Harness **“Find the Blueprint editing workflow for this project.”** Harness registers four skills. Three come from Epic's Claude Code plugin. The fourth, `unreal-engine-workflows`, selects engine guidance for your target. [Lookup instructions](skills/unreal-engine-workflows/SKILL.md)

| Source | UE version | What you can use |
| --- | --- | --- |
| Epic's official Claude Code plugin 3.1.2 (MIT), adapted for Harness | 5.8 and 5.9 | `unreal-mcp` operates the editor, `create-toolset` helps develop C++ or Python tools, and `unreal-skill` helps author editor Agent Skills. [Epic repository](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) |
| Workflows in the UE engine installation | 5.8 and 5.9 share **21**. 5.9 adds **60**, for **81** total. | The shared set covers cloth, Dataflow, Blueprint/editor tasks, Niagara and PCG. Additions include build and log analysis, Sequencer, AnimGenOffline, Kimodo, Mutable, UI, MetaSound, rendering, PCG Markdown and Wasm. Both shipped catalogues list every ID, provider module, path relative to `Engine/` and original desktop guidance. [21 shared entries](skills/unreal-engine-workflows/references/shared.csv) · [60 additions](skills/unreal-engine-workflows/references/ue5.9.csv) |
| Unreal Canvas and Unreal Assistant | 5.9 | Canvas 1.1.0 supplies `unrealcanvas-extension-author`. Query the canvas library with `list_skills`, `get_skill` and `resolve_skills`. Editor operations use `unreal-mcp`. Unreal Assistant uses that editor's registry. These integrations are counted separately from the 81 workflows. [Canvas and Assistant](skills/unreal-engine-workflows/references/canvas-assistant.md) |

The UE 5.9 catalog spans multiple builds. Pass `--engine` to count files in a specific installation and flag absent entries with `[source missing]`. We found 21/21 files on UE 5.8.4 (CL 58902052) and 78/81 on UE 5.9.0 (CL 61469031), where the three Wasm guides were absent. Widget animation resolves to `EditorToolset` first and falls back to `WidgetAnimationToolset` on older builds. Use `ListSkills` to check what the project exposes.

**Offline.** Give Harness the target `.uproject`, engine installation or explicit version. The lookup checks a numeric project association and the installation's `Engine/Build/Build.version` against any version you supply. Unknown versions and conflicting evidence stop selection. With just a version you can read the packaged guidance. With a matching installation you can also read the referenced Python, Markdown and C++ text. Epic's engine text and assets stay in that installation.

**Online.** Select the editor's endpoint on the Harness Plugins page. Harness identifies the responding project and engine, discovers the advertised registry tools, calls `ListSkills` and passes a returned key to `GetSkills` for full instructions, including Blueprint and project-defined skills. Available entries depend on the project's enabled modules. Switching editors or reconnecting requires fresh identification, schemas and keys. [Connection and identity](skills/unreal-mcp/references/operations.md#identify-the-editor)

## Security

The bundle gives an agent broad live access to a running editor, including
`ProgrammaticToolset.execute_tool_script` (arbitrary Python inside the editor process). Treat it
like "letting an assistant run arbitrary code". Commit or shelve before long MCP sessions and
review the diff afterwards. The upstream
[README](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin#security) has the
full threat model.

## Status and verification boundary

In isolated projects, the MCP client bundled with Harness 0.2.2-rc.5 read Blueprint Basics on UE 5.8 and all three new workflows on UE 5.9. UE 5.8 logs a `server/discover` error. The client falls back successfully, but the commandlet still exits with code 1. [Troubleshooting](skills/unreal-mcp/references/operations.md#troubleshooting-matrix)

**Earlier checks (1.2.0).** The Harness runtime skill tool loaded the packaged lookup. The DSH MCP client then called `ListSkills` and `GetSkills` against UE 5.8.4 (CL 58902052, a minimal editor commandlet project, 4 registered keys) and UE 5.9.0 (CL 60738873, a running editor project, 87 keys). Both returned complete Blueprint guidance. The 5.9 editor also returned the log-triage and PCG graph-generation instructions. All 21 and 78 source paths were checked in their respective installations. Clean-profile installation and the desktop Plugins-page click-through were outside that check. [Verification record](Docs/CHANGELOG.md)

## Repository layout

| Path | Purpose |
| --- | --- |
| [`package.json`](package.json) | Package manifest: `dsh.bundle.patch`, `dsh.client` (browser half and its `inject` modules), `exports["./client"]`, and the `engines.dsh` compatibility range. |
| [`cordis.patch.yml`](cordis.patch.yml) | Bundle patch layer: inserts the `unreal-engine-skills` row and the `unreal-mcp` row (whose `url` defaults to `UNREAL_MCP_URL` via a `!!js` expression). |
| [`lib/index.js`](lib/index.js) | Host half: skill registration from `skills/`, Unreal project detection and system-prompt context injection, the volatile `Config` (`port`, `path`) and the url sync. |
| [`lib/client.js`](lib/client.js) | Browser half: a hand-written `__ModuleLoader__.load` bundle (no build step) rendering the port form on the bundle page and the "Configure" entry on the `unreal-mcp` row. |
| [`skills/`](skills/) | Four Harness skill entries, MCP connection guides, versioned workflow catalogues and the offline reader. |
| `locale/` | Localization dictionaries. |
| [`Docs/publishing.md`](Docs/publishing.md) | Release, npm and plugin-market submission steps. |
| [`LICENSE`](LICENSE), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | License and upstream attribution. |

## Related projects

- [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)
  — the upstream Claude Code plugin (MIT). This repository is a port of it.
- [PeterTXPan/dsh-unreal-mcp](https://github.com/PeterTXPan/dsh-unreal-mcp) — another unofficial
  DeepSeek Harness bundle for the Unreal MCP server, independently maintained. This project
  differs in its plugin-page port form with hot reload and its targeting of the current 0.2.x
  Harness line; the two can be evaluated independently.

## Development

Public installs use `main`, which supports both engine series in one package. The maintainer's local `5.8` and `5.9` branches are available for changes specific to those lines.

The bundle ships as JavaScript. [Repository conventions](AGENTS.md) · [Changelog](Docs/CHANGELOG.md) · [Publishing guide](Docs/publishing.md)

Run `pnpm install --frozen-lockfile --ignore-scripts`, then `pnpm test`. The tests use Node's built-in
runner and do not compile code. The CI workflow runs the same checks on Node 22 and 24; its remote
result must be checked after pushing.

## License

[MIT](LICENSE) © 2026 liuli-zsl. Adapted skill material retains Epic Games' MIT notice; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Unreal Engine is a trademark of Epic Games, Inc.
This project is unofficial and is not affiliated with or endorsed by Epic Games.
