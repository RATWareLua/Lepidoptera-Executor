# Lepidoptera Executor

**WuWaExec — arbitrary C# execution inside Wuthering Waves.**

Lepidoptera is an in-process C# executor. It compiles and runs any C# source inside the running game, on the game's own Mono runtime, with the .NET 9 class library behind it. The script API, the YoRHa Bunker IDE, the MCP server and the demo hub (`LepidopteraHub`) are built on top of that capability.

## Main features

| | |
| --- | --- |
| Language | C# latest — top-level statements, `async`, `unsafe`, P/Invoke, threads |
| Compiler | Roslyn 4.12.0, in memory, in the game process; Release optimization by default |
| Decompiler | `ICSharpCode.Decompiler` (ILSpy engine) over assemblies mapped in process memory |
| Runtime | .NET 9 reference assemblies in `refs/`; full BCL |
| IDE | YoRHa Bunker Dark overlay IDE with tabs, wheel tab scrolling, completion, diagnostics and task manager — see [IDE.md](IDE.md) |
| Game access | Live runtime reflection (`FindType`, `dynamic`), or opt-in `// references: game` for typed compilation |
| Execution | One compile/run job at a time on a worker thread of the game's Mono runtime; game objects on the game thread (`OnGameThread`, `OnEveryFrame`, `OnGameTick`) |
| Lifetime | Cooperative stop (`StopToken`, `IsStopRequested`, `Sleep`); callbacks, watches and hooks unload cleanly with the script |
| Feedback | `Print` history (4096 lines), Roslyn diagnostics, black-box recorder (`recorder.log`), performance guide in [PERFORMANCE.md](PERFORMANCE.md) |

A script is a plain `.cs` file:

```csharp
using static Executor.World;

Print("Hello from the Executor");

OnGameThread(() =>
{
    var p = Player.Position;
    Print($"player at {p.X}, {p.Y}, {p.Z}");
});
```

### How game access works

Game assemblies change with every patch, so scripts do not depend on dumped DLLs. By default a script compiles against the .NET 9 reference assemblies and accesses the game through the live runtime:

- `FindType("Name")` resolves a type from loaded assemblies, game assemblies first.
- `dynamic`, `Activator` and `MethodInfo.Invoke` reach members dynamically.
- `GameIndex` indexes non-system assemblies once on a low-priority thread after start.
- Adding `// references: game` compiles against real game metadata copied once from process memory for full typing and language-service diagnostics.

## What is included

- **Desktop Loader (`LepidopteraLoader.exe`)** — YoRHa Bunker Dark Win32 + D3D11 + ImGui launcher:
  - pulls `LepidopteraExecutor-payload.zip` of the latest release from GitHub (`RATWareLua/Lepidoptera-Executor`) and checks it against `SHA256SUMS.txt`;
  - installs the managed core, compiler, decompiler and triggers `install-third-party.cmd` for Roslyn / .NET 9 up to the `GAME READY` state in one button;
  - configures `mcp.cfg`, `Bearer.token` (copy / reveal / regenerate / Claude Code command), `menu_key.cfg` and `panic_key.txt` (multi-key chord capture, 2–4 keys);
  - checks PE32+ validity, target process status, `Lepidoptera_ExecutorWords` telemetry and logs (`executor.log`, `recorder.log`).
- **Runtime and host** — Roslyn host, `Executor.Entry` (`Start`, `Submit`, `Check`, `Poll`, `Status`, `Diagnostics`), task manager, frame/tick callbacks, output capture and black-box recorder.
- **Script API** — `Executor.Api`, `Executor.World`, `Draw`, `Nier`, `Mouse`, `Keyboard`, `Clipboard`, `Texture`, `Shaders`, `Hooks`, `MethodHook`. Full surface: [API.md](API.md).
- **Shaders** — `Shaders.CompileFile` and `Shaders.Patch` draw what the game draws with a pixel shader of the script, written in HLSL and changed while the game runs. The guide: [SHADERS.md](SHADERS.md).
- **MCP server** — JSON-RPC 2.0 over a loopback HTTP listener (`127.0.0.1`): write, compile and run scripts, browse live API, disassemble IL, decompile game types and query the language service. See [MCP.md](MCP.md).
- **Hooks** — native detours through MinHook (`Hooks`) and managed method detours (`MethodHook`).
- **Decompiler** — `ICSharpCode.Decompiler` over assemblies mapped in process memory.

## Directory layout

```text
Lepidoptera Executor\
  Executor.Core.dll         managed executor: runtime host, script API, MCP tools
  runtime\                  Roslyn, compiler/decompiler hosts and .NET 9 runtime DLLs
  refs\                     .NET 9 reference assemblies and Executor.Core.dll
  scripts\                  scripts and multi-file projects (e.g. LepidopteraHub)
  dumps\                    output of config_dump.cs
  trails\                   path data of map_heat.cs
  token\Bearer.token        MCP bearer token
  mcp.cfg                   MCP toggle and port
  menu_key.cfg              menu toggle virtual key code
  panic_key.txt             panic chord (2-4 Unreal key names joined with '+')
  loader.cfg                desktop loader preferences
  release_version.txt       installed GitHub release tag
  executor.log              executor log
  recorder.log              black-box timeline
```

## Quick start

1. Place `LepidopteraLoader.exe` in a folder of your choice and run it.
2. Open the **`PAYLOAD`** tab and click **`INSTALL FROM GITHUB`** — this downloads the payload of the release, unpacks the managed core, compiler and decompiler and fetches the verified Microsoft Roslyn and .NET 9 packages into `Documents\Lepidoptera Executor\`.
3. Launch the game and click **`DEPLOY MODULE`** on the **`DEPLOY`** tab.
4. *(Optional)* In the **`CONFIG`** tab, enable MCP (`127.0.0.1:47615`), copy the generated `claude mcp add` command and adjust hotkeys (`menu_key.cfg` / `panic_key.txt`).
5. *(Only to write shaders)* Unpack `LepidopteraExecutor-modding.zip` of the release into `Documents\Lepidoptera Executor\`. It holds the shader compiler, the guide and an example; nobody else needs it.

## Documentation

- [API.md](API.md) — complete C# script API reference
- [SHADERS.md](SHADERS.md) — pixel shaders of your own, from the first one to layers and occlusion
- [IDE.md](IDE.md) — YoRHa Bunker in-game IDE guide
- [MCP.md](MCP.md) — MCP server setup, security and tools
- [PERFORMANCE.md](PERFORMANCE.md) — profiling and optimization guide for frame callbacks

## Notes

- The Executor is client-side and runs in your game process using client paths; server-side refusals stay refused.
- A running script stops cooperatively when it checks `StopToken` / `IsStopRequested` or calls `Sleep`.
- License: BSD-3-Clause, Copyright (c) 2026 RATZone. See [LICENSE](LICENSE).
