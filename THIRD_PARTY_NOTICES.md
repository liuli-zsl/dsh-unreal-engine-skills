# Third-party notices

## Epic Games — Unreal Engine Skills for Claude Code

`dsh-unreal-engine-skills` is an unofficial port of
[EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)
(upstream version 3.1.2) to DeepSeek Harness.

Adapted material:

- the three client skills (`unreal-mcp`, `create-toolset`, `unreal-skill`, including
  the `unreal-mcp` reference documents);
- the logic of the upstream `SessionStart` hook, reimplemented as a Harness system-prompt
  context provider in `lib/index.js`;
- the upstream MCP endpoint setup, reimplemented as an `@deepseek-ai/dsh-mcp-client` loader row
  in `cordis.patch.yml` instead of a generated `.mcp.json`.

The Harness packaging, Plugins-page form, browser bundle and endpoint synchronization are original to this project.
The two catalogues in `skills/unreal-engine-workflows/references/` build on liuli-zsl's original desktop
guidance and source paths from the companion `codex-unreal-engine-skills` project at commit `fb0dbbe`.
Users read Epic's engine text from their installation, Blueprint skill instructions from the editor registry
and Canvas resources from the Canvas service. Epic's engine content is subject to the
[Unreal Engine terms](https://www.unrealengine.com/eula/unreal).

The upstream project is distributed under the MIT License:

```text
MIT License

Copyright (c) 2026 Epic Games, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Trademarks and affiliation

Unreal Engine and Unreal Editor are trademarks or registered trademarks of Epic Games, Inc. in the
United States and elsewhere. This project is unofficial and is not affiliated with, endorsed by, or
sponsored by Epic Games, Inc. or DeepSeek.

The MCP tools and toolsets that this bundle connects to are provided by the Unreal Editor's own
`ModelContextProtocol` and `AllToolsets` plugins. They are not part of this package.

## UE 5.9 catalog update (2026-12-14)

The [5.9 catalog](skills/unreal-engine-workflows/references/ue5.9.csv) combines builds. CL 61469031 adds AnimGenOffline, Kimodo and Mutable to the coverage recorded for CL 60738873. Widget animation moved to EditorToolset. The reader also recognizes the older WidgetAnimationToolset path. The three Wasm guides were present in the earlier installation and absent in the later one. The two catalogs now cover 81 distinct topics across UE 5.9 installations, including the 21 shared with UE 5.8. Only original summaries and relative paths are bundled.
