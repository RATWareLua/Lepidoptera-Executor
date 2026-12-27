# WuWaExec: the MCP server of the Executor

The Executor contains a Model Context Protocol server, so an agent (Claude Code or any MCP client) can write C# scripts, compile and
run them inside the game, read the output and browse the game's managed API. It is part of the Executor project; the Lepidoptera framework
does not know about it.

## What it is

| Layer | Language | Does |
|---|---|---|
| Transport and protocol | native C++ (`native/mcp/`) | Winsock on a non-blocking loopback listener, HTTP/1.1, JSON-RPC 2.0, MCP handshake, authentication |
| Tools | managed C# (`managed/Executor.Core/Mcp/`) | compile, run, files, type browser, IL disassembler; each call runs on its own thread |

The native side is pumped from the frame tick (no thread, no TLS), every third frame and, while a request is being served, every frame: it
accepts, reads, parses, hands a `tools/call` to the managed side, polls the result and writes the answer. A call that takes seconds never
blocks a game frame. Up to twelve connections are kept; an idle one makes room for a new client (first one that has not shown the token),
and while all of them are busy a client waits. A connection that is silent for a minute, does not take its answer or does not bring its
request to an end within a minute is closed; the time that the game stands still (a loading screen) does not count. When the port is taken
or the network library is not loaded yet, the server tries again every five seconds.

## Switching it on

`Documents\Lepidoptera Executor\mcp.cfg` (created disabled on the first start):

    enabled=1
    port=47615

The token is the first line of `Documents\Lepidoptera Executor\token\Bearer.token`. When the file is missing or empty the executor generates a
64 character token and writes it there. Any token you put there is used as it is, as long as it is 1..256 printable ASCII characters
without spaces; otherwise the server stays off and `executor.log` says why.

Register it in Claude Code once:

    claude mcp add --transport http --scope user WuWaExec http://127.0.0.1:47615/mcp --header "Authorization: Bearer <token>"

The Executor tab of the NieR menu shows the state ("MCP: listening on 127.0.0.1:47615, 1 connection(s), 12 requests, 3 tool calls").
`Lepidoptera_ExecutorWords` 7..12 carry it for diagnostics: MCP state (0 off, 1 listening, 2 failed), port, accepted connections, handled
requests, rejected requests, tool calls.

## Security

- Listens on 127.0.0.1 only, with `SO_EXCLUSIVEADDRUSE` (another process cannot bind the same port to steal requests).
- Every request needs `Authorization: Bearer <token>` (compared in constant time). The `Host` header must be `127.0.0.1:<port>` or
  `localhost:<port>`, and an `Origin` header is accepted only from those same origins, so a web page cannot reach it (DNS rebinding).
- Endpoint `POST /mcp` only; `GET` is refused (the server has no event stream). No CORS headers.
- All of that is decided by the head of a request, before its body is read.
- Limits: headers 16 KiB, body 8 MiB, JSON nesting 48, 128 members per object, 12 connections, 8 concurrent tool calls, 300 s per call.
- `initialize` answers with an `Mcp-Session-Id`; it tells the clients apart, so that one cannot cancel the call of another by its id.
- Protocol revisions 2025-11-25, 2025-06-18, 2025-03-26 and 2024-11-05. A request whose `MCP-Protocol-Version` header names another one gets 400.
- Everything crossing the boundary is validated: the request body must be valid UTF-8 and valid JSON before it reaches the runtime; the
  runtime's ticket, tool list and result are checked before they are written to a socket; strings written by the managed side are
  sanitised (lone surrogates become U+FFFD) and results are capped at 200000 characters.
- The managed side parses and writes JSON with its own scanner (`Mcp/Json`); `System.Text.Json` is not used there, so no JSON exception
  can reach a game thread.

Anyone holding the token can run arbitrary C# in the game process, so treat `Bearer.token` like a password.

## Tools

Start with `get_environment` (rules, helper API, recipes), then `executor_status`.

| Tool | Purpose |
|---|---|
| `executor_status` | host state, running job, game type index, game thread pump, runtime |
| `get_environment` | how scripts run, thread and stop rules, the `Executor.Api` surface, verified recipes |
| `read_log` | tail of `executor.log` |
| `list_scripts`, `read_script`, `write_script`, `edit_script`, `delete_script` | the saved scripts (the IDE's Solution Explorer shows the same files); write and edit can compile with `check` |
| `create_folder`, `delete_folder`, `rename_path`, `find_in_scripts`, `project_info` | the scripts folder as a tree: a script name may be a path (`lib/helpers.cs`); folders are created, deleted (empty ones, or with `recursive`) and renamed or moved with what is in them; Find in Files over the saved scripts (text or regular expression, with or without case); what a run of a script builds (its `// include:` files, or the files of its `project.exec` folder) |
| `check_code` | compile only (inline `source` or a saved `script`), diagnostics with 1-based positions |
| `run_code` | compile and run, returns diagnostics, output and any exception; `wait_ms` up to 120 s |
| `get_output` | numbered history of `Print` output, with `since`, `limit` and `wait_ms` for long polling; without `since` the newest lines that match the filters, however far back they are (`recording` and `net_log` read the same way) |
| `stop_script` | without `name`: cooperative stop of the running job; with `name`: stops that script as a whole (job, frame callbacks, watches, rollbacks), the same as the IDE's stop button |
| `start_script`, `unload_script`, `reload_script` | start a saved script unless it already runs (never toggles it off); take it out of the game (its job and its tasks are told to stop too); compile it and, if that succeeds, let it take the place of the earlier run. `list_scripts` marks the running ones |
| `recording` | the black box: one timeline, always on, of script output, jobs, frame callbacks, network traffic, game-state changes, tags, hitches; every entry names the script that caused it; `previous` reads the file of the earlier session (`recorder.1.log`, or an older one when this session has filled files of its own) |
| `game_state` | what the game is doing now: player and pawn, team readiness, loading, UI windows with the flags of stuck ones, connection |
| `hitches` | the frame callbacks (and the OnGameThread queue) that took longer than a threshold, with worst time and count per script |
| `list_frame_callbacks`, `remove_frame_callback`, `pause_frame_callback`, `resume_frame_callback` | the task manager: the resident callbacks of `OnEveryFrame` and `OnGameTick` (kind, state, ticks, average and maximum microseconds per tick, the script's status text), the callbacks that ended recently with the reason, the running script; removal, pause and resume by name or `*` |
| `list_native_hooks`, `remove_native_hook` | the native hooks of `Hooks.Install` (slot, address, mode, patches, calls; with a slot also its recent calls with their eight first integer arguments); removal by slot or `-1` for all |
| `build_config` | the build configurations (Debug, Release, those of `build.config`): list, show, select, create, set, delete, problems, file; `run_code`, `check_code`, `start_script` and `reload_script` take a `config` |
| `assembly_images` | the managed assemblies found in the memory of the game process (the game's own assemblies have no file): name, version, view address, types, methods; `list` asks the runtime what it has loaded, `scan` also looks through the whole memory (about 10 s), `add` takes a file |
| `decompile` | C# of one type or one member (by name or by metadata token) of an assembly in memory, with ICSharpCode.Decompiler (the engine of ILSpy); `find` lists types, `members` lists members with tokens and IL sizes; limits: 256 KB of IL per method, 1 MB per type, 4 million characters of output; calls run side by side, and one that is not done within `wait_ms` (default 45000, 0 only starts it) answers with a number whose result is read later with `request` |
| `language` | what the IDE's language service says about a place of a script: `quickinfo` (the symbol, its declaration, where it lives), `signature` (the overloads of the call, the active parameter), `definition` (a line of the script, a file of its project, a type of the game, or the framework), `outline` (the declarations of the script with their reference counts), `references` (every place of a symbol in all files of the project) and `rename` (the places to change for a new name in `argument`; nothing is written); `// references: game` at the top of a script makes it typed against the game's real assemblies |
| `list_assemblies`, `list_namespaces` | what is loaded, the namespace tree with type counts |
| `search_types` | find types by name (substring or `*`/`?` wildcards), filters for namespace, kind, assembly, scope |
| `get_type` | C#-like declaration of a type: bases, interfaces, constructors, constants, fields, properties, events, methods |
| `search_members` | find methods, properties and fields by name across types, bounded by `budget_ms` |
| `get_method_il` | disassembled IL of a method with resolved calls, fields, strings, locals and exception clauses |

The type tools read the live runtime through reflection, so they always match the running game version. They do not compile or stop
anything, and they never touch the game's assemblies except to read metadata.

## Decompiler

`Executor.Decompiler.dll` (with `ICSharpCode.Decompiler`, the engine of ILSpy, from NuGet) sits in the payload's `runtime\` like the compiler. It is loaded in the background at the start and run once over a small type, so that
the first request does not pay for compiling the engine.

The game's assemblies have no file; they are read from memory (`AssemblyImages`). Mono itself says where the image of a loaded assembly is (`mono_assembly_get_image`, `mono_image_rva_map`), so the catalog is filled within
milliseconds and brought up to date whenever a name is not known. The whole memory is swept (about 2.5 GB in 10 s: a CLI header at RVA 0x2008 whose metadata RVA leads to a `BSJB` root) only with `assembly_images scan`, or when
the runtime cannot say where an assembly is that somebody asked for. Reading goes through `ReadProcessMemory`. The images are mapped without PE headers, so the headers are put back around a copy of the view (one `.text`
section at RVA 0x2000) and the decompiler reads that; of the assemblies it refers to only the metadata is copied.

It decompiles one type or a few members at a time, never a whole assembly. Up to three requests decompile at once, each on a thread of its own with a 16 MB stack; searches and member lists do not queue behind them. A request ends
when its call is cancelled, also while it waits. A method body above 256 KB of IL, a type above 1 MB of method code or output above 4 million characters are refused or cut. What was opened (the copies, the type system, the index
of the type names) is shared by all requests and stays until five minutes have passed without one, until it is larger than 512 MB, or until the game has another build of the assembly loaded.

Scripts reach the same through `GameSource` (see `API.md`).

## Which script something belongs to

What a script leaves in the game (frame callbacks, hooks, events, tag listeners, menu cards, windows, textures, undo actions, watches) belongs to the run that registered it, and code called back from there runs in the name of
that run again: what it registers in its turn, what it prints and its `StopToken` are those of its own script, whichever script happens to be running. A project belongs to its entry, from whichever of its files it was started.
Names are the same whatever the case of their letters, and a script keeps what it left when its file or folder is renamed.

## Script helpers added for agents

`Executor.Api`: `StopToken`, `IsStopRequested`, `Sleep(ms)` (observes stop), `OnGameThread(...)` (runs a delegate inside the game's
`Core.RegisterPreTick` callback and returns a `Task`), `OnEveryFrame(name, seconds => ..., onRemoved)` (a resident per-frame callback, replaced by the
same name, removed with a cleanup on an error), `OnGameTick(...)` (the same on the game's own tick, not while paused), `PauseFrameCallback`,
`ResumeFrameCallback`, `SetStatus(...)`, `FindType(name)`, `Dump(object, depth, includeNonPublic)`; and the game helpers `Player`, `Input`, `Vec3`
(see `API.md`).

## Tests

`ctest --test-dir build -C Release` runs `LepidopteraExecutorTaskTest` (the parser of the task snapshot, 14 checks) and `LepidopteraExecutorMcpTest`: JSON and UTF-8 validators, JSON-RPC, settings, the HTTP parser (with
3000 noisy buffers), and the real server over real sockets resolved through Anthropophag: handshake, every error status, authentication,
chunked bodies, `Expect: 100-continue`, pipelining, slow clients, clients that do not read, cancellation, client disconnect, connection
limit, idle eviction, 120 hostile connections, restart on the same port, exclusive port use. It also passes under AddressSanitizer
(`cmake -S . -B build-asan -G "Visual Studio 17 2022" -A x64 -T ClangCL -DEXECUTOR_ASAN=ON`).

The managed tools are checked by `dotnet run --project managed/Executor.SmokeTest -c Release -- <payload dir> --mcp` (every tool, error
paths, stop, lone surrogates, token files, and a comparison of the JSON scanner with `System.Text.Json` on 24000 mutated documents).

## Rules of the project and how they are met

- No SEH or C++ exceptions, no recursion, no `thread_local`, no dynamic static initialisation, every loop bounded: the product audit
  ("Manual-map product: zero imports/TLS/CRT initialization/SEH handlers") passes.
- The Winsock exports are resolved by Anthropophag from hashes (`ANTHROPO_HASH_SEED` must be the same for every translation unit, so
  the Executor targets define it); the binary contains no network API names. The module is never loaded by the Executor: if it is not
  loaded in the process, the server reports that and stays off.
- The Executor project calls those exports directly as function pointers, as the platform manager does for its own user32 calls.
  They do not go through the manager, because the manager belongs to the framework and the framework was left untouched.
