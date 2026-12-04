# Lepidoptera Executor

**WuWaExec — arbitrary C# execution inside Wuthering Waves.**

Lepidoptera is an in-process C# executor. It compiles and runs any C# source inside the running game, on the game's own Mono runtime, with the .NET 9 class library behind it. The script API, the MCP server and the demo scripts are built on top of that one capability.

## Main feature

| | |
| --- | --- |
| Language | C# latest — top-level statements, `async`, `unsafe`, P/Invoke, threads |
| Compiler | Roslyn, in memory, in the game process; Release optimisation by default |
| Runtime | .NET 9 reference assemblies in `refs/`; the whole BCL |
| Game access | live runtime reflection (`FindType`, `dynamic`), or opt-in `// references: game` for typed compilation |
| Execution | one compile/run job at a time, on a worker thread of the game's Mono runtime; game objects on the game thread (`OnGameThread`, `OnEveryFrame`, `OnGameTick`) |
| Lifetime | cooperative stop (`StopToken`, `IsStopRequested`, `Sleep`); callbacks and hooks go with the script |
| Feedback | `Print` history (4096 lines), Roslyn diagnostics, exceptions with file and line in Debug |

A script is a `.cs` file. There is no DSL and no command whitelist: the compiler takes the source, the runtime runs it.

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

Game assemblies change with every patch, so the executor does not compile against dumped DLLs. By default a script compiles against the .NET reference assemblies and reaches the game through the live runtime:

- `FindType("Name")` resolves a type from the loaded assemblies, game assemblies first.
- `dynamic`, `Activator` and `MethodInfo.Invoke` reach members the compiler does not know.
- `GameIndex` lists the types of every non-system assembly from the live runtime's reflection, once, on a low-priority thread after start (about 80 thousand types in 4 seconds in Wuthering Waves). It only reads metadata and never locks the game's assemblies.
- A script that starts with `// references: game` is compiled against the real game assemblies' metadata, copied once from process memory, so the compiler knows every type and member. The first use needs a memory scan (about 10 seconds); a game type that shares a name with an executor helper is qualified (`Executor.Player`).

## What the Executor includes

- **Runtime and host** — Roslyn host, `Executor.Entry` (`Start`, `Submit`, `Check`, `Poll`, `Status`, `Diagnostics`), task manager, frame and tick callbacks, output capture, the black-box recorder.
- **Script API** — `Executor.Api` (`Print`, `StopToken`, `Sleep`, `OnGameThread`, `OnEveryFrame`, `OnGameTick`, `SetStatus`, `Dump`, `FindType`), `Executor.World` (`Singleton`, `Component`, `NetCall`, `NewMessage`, `Await`, `Tags`, `Events`), `Draw`, `Nier`, `Mouse`, `Keyboard`, `Clipboard`, `Texture`, `Hooks`, `MethodHook`. The full surface is in [API.md](API.md).
- **MCP server** — JSON-RPC 2.0 over a loopback HTTP listener: write, compile and run scripts, read output, browse the live API, disassemble IL, decompile game types, ask the language service. See [MCP.md](MCP.md).
- **Hooks** — native functions through MinHook (`Hooks`) and managed methods through generated detours (`MethodHook`).
- **Decompiler** — ICSharpCode.Decompiler (the ILSpy engine) over the assemblies mapped in the process.

## Demo scripts

The `scripts/` folder in the archive is a demo pack, not the product. It shows what the executor can reach; every file is ordinary C# and can be edited, extended or deleted.

**Status: rough release.** A large amount of work is not done, and the scripts are generally buggy. Some are experiments or concepts, some implement only part of a feature, and a game update can break names and offsets. `auto_quest.cs` is known to be heavily bugged. When a script leaves you stuck, `panic.cs` (`Ctrl+Shift+F5`) leaves the world and returns to the login screen; if the game is still in a bad state, restart it. To fix a broken script, ask an agent to debug it over MCP.

| Area | Demos | What they demonstrate |
| --- | --- | --- |
| Combat | `kill_aura`, `kill_aura_menu`, `god_mode`, `immunity`, `infinite_skills` | hit reports through the game's own damage path, buff hooks, cooldown and energy control |
| Movement | `freecam`, `noclip`, `fpv_drun`, `map_teleport`, `jesus`, `stamina`, `motorcycle_jump`, `VEH_Mod` | camera and input ownership, client teleport, vehicle physics, multi-file projects |
| Loot and world | `auto_loot`, `auto_absorb`, `auto_break`, `auto_challenge`, `auto_pollutant`, `auto_quest`, `cenobite_configuration`, `open_waypoints`, `WorldPuzzles`, `lifer`, `tetris_win` | request-level automation driven by the game's own classifications, not ids |
| Visuals and UI | `esp`, `draw_showcase`, `weather`, `effect_filter`, `no_dither`, `custom_uid`, `map_heat`, `oculus_map`, `nier_menu` | Draw API, world-map overlays, menu widgets |
| Client state | `skin_unlock`, `skip_story`, `input_unlock`, `panic` | model and view control, stuck-state recovery |
| Data and reverse engineering | `config_db_copy`, `config_dump`, `oculus_list`, `tidal_list`, `map_dll`, `ret_ball`, `ret_on_stack`, `hello_world` | config database extraction, static entity tables, manual mapping, raw memory |

The full catalog, with hotkeys and per-script notes, is in `scripts/README.md` inside the archive.

## Archive layout

```
Lepidoptera Executor\
  Executor.Core.dll      managed executor: runtime host, script API, MCP tools
  runtime\               Roslyn, the compiler and decompiler assemblies, dependencies
  refs\                  .NET reference assemblies used to compile scripts
  scripts\               demo scripts and two multi-file projects
  dumps\                 output of config_dump.cs
  trails\                path data of map_heat.cs
  token\Bearer.token     MCP bearer token
  mcp.cfg                MCP switch and port
  build.config           extra build configurations
  executor.log           executor log
  recorder.log           the black-box timeline
```

## Quick start

Load the payload into the game process with the loader of your build.

MCP is off by default. Set `enabled=1` and `port=47615` in `mcp.cfg`, then register the server:

```
claude mcp add --transport http --scope user WuWaExec http://127.0.0.1:47615/mcp --header "Authorization: Bearer <token>"
```

The token is the first line of `token\Bearer.token`.

Run code with `run_code`, or start a saved demo with `start_script`. `hello_world.cs` is the smallest one; `esp.cs` (NumPad `6`) and `noclip.cs` (NumPad `9`) show the game side.

Native integrations drive the executor through `Executor.Entry`: `Start(payloadDirectory)`, `Submit(source)`, `Check(source)`, `Poll()`, `Status()`, `Diagnostics()`. `Submit("@name")` runs `scripts\name.cs`.

## Notes

- The Executor is client-side. It runs in your game process and uses the game's own client paths; it does not proxy or change the server. A request the server refuses stays refused.
- A running script cannot be killed; it stops when it checks `StopToken` / `IsStopRequested` or calls `Sleep`. An endless loop that never checks keeps the host `Running`.
- Demos are written against a specific game build. A patch can rename a type or member; scripts report the missing name and stop instead of guessing. `head_follow.cs` is a fun script that depends on native animation offsets: it needs a manual update after every patch and is unlikely to be updated.
- `oculus_map.cs` is marked in its header as a concept, not a finished tool.
- License: BSD-3-Clause, Copyright (c) 2026 RATZone. See [LICENSE](LICENSE).
