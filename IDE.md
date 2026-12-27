# Executor IDE: design

An in-game C# IDE for the Executor, drawn with the framework's own ImGui on the Direct3D layer (its windows carry the `[DX]` marker; the NieR menu is only ever on the Canvas, so the IDE and the script overlay are always above the menu), laid out like Visual Studio.

## Editor component (decided)

[goossens/ImGuiColorTextEdit](https://github.com/goossens/ImGuiColorTextEdit) (MIT, maintained in 2026), two files (`TextEditor.cpp/.h`) built as vendor code in this project.

Why it fits, checked in its source:
- ImGui 1.92.9b, the exact version the framework vendors; no regex (the old fork's `std::regex` problem is gone); no threads, no filesystem, no iostream.
- C# language definition built in; extendable highlighting.
- Squiggles and line markers with tooltips (Roslyn diagnostics), completion, parameter help while you type a call (the overloads, the active parameter in colour, Ctrl+Up/Down to switch), hover for what a symbol is, F12 for its definition (a line of the script, or the decompiled source of a game type in a read-only tab), find/replace, undo/redo,
  multi-cursor, bracket matching, folding, minimap, line decorators, an LSP bridge example.
- Only 3 `try` and 2 `throw` sites: patched out for the freestanding image (vendor code is exempt from the style rules; SEH and
  exceptions stay banned).

Rejected: Zep (27k lines with threads, mutexes, filesystem, exceptions; idle for about two years). Its Vim code is used as a reference only.

Vim bindings are written by us as a controller on top of the editor's public API (cursor, selection, insert, delete, undo): normal,
insert, visual and ex modes, motions, operators with counts, registers, dot repeat, `:w :q :e`. It is optional (View, Vim mode) and
isolated in `native/ide/vim/` so it can be reused.

## Layout (Visual Studio)

| Area | Content |
| --- | --- |
| Menu bar | File (New, Open, Save, Save As, Close), Edit (Undo, Redo, Find, Replace, Format), View (panels, Vim mode), Build (Compile F6, Configuration, Edit configurations), Run (Start F5, Stop Shift+F5), Tools |
| Left, Solution Explorer | `scripts/*.cs` tree, References node (the payload `refs`), later a game type browser |
| Centre | document tabs, the editor, squiggles and gutter markers from diagnostics |
| Bottom | Output, Error List (click jumps to the line), Tasks (the task manager: the resident `OnEveryFrame` and `OnGameTick` callbacks with ticks, average and maximum time, status; Pause, Resume, Remove, Pause all, Resume all, Remove all, Stop script), later Watch |
| Status bar | line:column, mode (INSERT / VIM NORMAL), runtime state, last compile time |

The IDE is an ImGui window (`Draw`), so it is independent of the NieR menu: a button in the Executor tab shows and hides it.

## Compiler side

`Entry` gains structured calls next to `Submit`: `Analyze(source)` (diagnostics with line, column, id, severity, message; debounced
live analysis) and `Complete(source, position)` (members and symbols from the semantic model).

### References come from the live runtime, never from files

Game assemblies change with every patch and may be obfuscated, so neither dumped DLLs nor raw metadata read from memory are used.
Like Roblox executors, which expose whatever the running game reports and build their API dump from it:

1. The truth is the runtime's own reflection (`Assembly.GetTypes`, `GetMembers`): it shows exactly the names the game runs with.
2. From it the Executor generates declaration-only C# (namespaces, types, members, empty bodies) and compiles it with Roslyn in
   memory under the real assembly names (`Aki.Game`, ...). Scripts compile against these stubs and bind to the real assemblies at run
   time, as with reference assemblies. The stubs are cached by a hash of the type list, so a patch regenerates them by itself.
3. A dynamic layer in `Executor.Api` (`Game.Type("Ns.Name")`, `Game.Get(obj, "Field")`, `dynamic`) works even for types a stub could not describe.
4. Completion and the object browser read the same data.

## Phases

1. Window, documents, `scripts/` store, Run (F5), Output, diagnostics as squiggles after compile.
2. Live analysis, Error List, completion, find/replace UI.
3. Vim controller.
4. Reflection-generated reference stubs, the dynamic layer, completion from them, object/type browser.
5. MCP: JSON-RPC 2.0 over HTTP with a token, so agents can browse, edit, compile and read output. Done: see `MCP.md`.

## Work after the first IntelliSense (the plan is `IDE_PLAN.md`)

The IDE follows Visual Studio. What exists, besides the editor, completion, hover, parameter help and F12:

- **Solution Explorer** is a tree of the scripts folder: folders open and close, a folder with `project.exec` is marked as a project. The context menus make scripts and folders, rename or move them (a path typed
  in the dialog moves), delete (with a question) and copy the path. Files changed outside the IDE (an agent over MCP) are seen within two seconds: a tab without edits is reloaded, one with edits says
  "changed on disk".
- **Projects of several files**: `// include: lib/helpers.cs, other.cs` in a script, or a folder with `project.exec` (`entry = main.cs`, `exclude = old/*.cs`, `config = Debug`, `references = game`) whose every file is built
  together; Run on any file of the project runs its entry. Errors name their file (the Error List has a File column and opens it), exception frames name file and line from the PDB, completion, hover,
  F12, references and rename see all the files.
- **Check while typing**: a file is parsed again only around the edit, and after an edit inside a body only that file is checked (0.2 s in a project of 47000 lines, where the whole takes 5 s). The warnings
  about fields that are never used need every file: while you type they are those of the last whole check, Build, Run and the tools of the MCP server find them anew.
- **Navigation**: Go to File (`Ctrl+P`, letters in order), Go to Line (`Ctrl+G`), Back and Forward (`Alt+Left/Right` or `Ctrl+-` / `Ctrl+Shift+-`, the mouse side buttons, the toolbar) through the places of jumps, `Ctrl+PageUp/PageDown` for the previous and next tab, the navigation bar's right list holds the
  members of the file with the one at the caret shown, F12 into another file of the project.
- **Symbols**: Find All References (`Shift+F12`, or a click on the **Code Lens** note after a declaration) fills the References panel; the other places of the symbol under the caret are highlighted;
  `F2` renames the symbol in every file of the project, with what overrides or implements it, constructors, calls of extension methods and the properties of records; a name that a library fixes is refused (open files are edited, others are rewritten; the undo history of an edited tab starts again). Hover and parameter help show the `///` and the
  .NET XML documentation.
- **Find in Files** (`Ctrl+Shift+F`): text or regular expression, with or without case, over all scripts; the hits open at their place.
- **Tabs**: middle click closes, a context menu (Close, Close Others, Close All, Save, Copy Path), a question before closing a changed tab, Save All (`Ctrl+Shift+S`), reopen a closed tab (`Ctrl+Shift+T`),
  the tabs of the last session come back when the runtime starts.
- **Editing**: toggle comment (`Ctrl+/`), duplicate line, word wrap, code folding, Code Lens, all in the Edit and View menus. The status bar shows the line and column, the carets, errors and warnings, the configuration, the script that runs.

- **Key bindings** are all configurable: Tools, Keyboard Shortcuts. Every command (save, run, rename, go to definition, tabs, history...) has one or more chords; `+` adds one by pressing it, a chord's `x`
  removes it, Reset restores a command's defaults. A chord belongs to one command: assigning it takes it from the one that had it, and the dialog says so. Shortcuts can also be added for **running a saved
  script** or **sending a task command** (`stopscript`, `removeall`, `pauseall`, `resumeall`). Plain letters are refused as chords (they are for typing); function keys may stand alone. The bindings that differ
  from the defaults are kept in `ide_keymap.txt` of the payload folder (`custom<TAB>id`, `bind<TAB>id<TAB>chord...`; a chord is written `Ctrl+Shift+S`, keys by their ImGui names: `LeftArrow`, `PageUp`, `F5`).
  Ctrl+Z/Y, Ctrl+/, parameter-help keys and the editor's own find are the editor's and are not in the list.

The native side of this was written without a game start and is checked by the compiler and the unit tests of its parsers only: look at it in the game before relying on it.

## Fonts

Code needs a monospace font. `Session::AddFont` takes up to 8 TTFs per session; a small open-licence font (Latin and Cyrillic) is embedded.

## Measurements (Wuthering Waves, live, 2026-10-24)

Where the 8192-triangle frame goes (offline preview, dense script, 1600x900): the code editor 5460 (96 percent of it glyphs, two
triangles per non-space character; minimap, line numbers, bracket and line highlight together under 200), the NieR menu about 2180,
every other IDE panel about 590. A frame over the budget is dropped whole, so the IDE looks frozen.

Cost of one texture create or replace through the framework (`Image::Create` / `Replace`, baseline frame 18-20 ms), probe in
`probes/texture_cost`:

| Image | Content | CPU ms | Worst of the next frames, ms |
| --- | --- | --- | --- |
| 64 KB | text or empty | 20 | 38 |
| 256 KB | random noise | 745 | 100 |
| 256 KB | text or empty | 8-10 | 24-27 |
| 1 MB | text | 20-35 | 39-54 |
| 2 MB | text | 38-58 | 54-74 |

The cost follows the size of the encoded PNG plus a fixed 8-20 ms: noise is about 80 times slower than text of the same size.
Consequences: baked blocks must stay near 256 KB (about 9 ms), at most one bake per frame, only after the text has been idle; a
static glyph atlas (about 0.6 MB) is a one-time create at start.

Reloading a framework DLL in a running game (unmap, map again) crashes or hangs it, with or without Mono.
