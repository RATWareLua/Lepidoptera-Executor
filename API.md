# Executor API

Three surfaces: what a **script** can use, what the **host** exposes to the native side (and to the IDE), and the **diagnostics** a
mapper can read. This is the state of the code, nothing planned.

## 1. Writing a script

A script is a C# file with top-level statements, compiled by Roslyn (C# latest, Release optimisation, unsafe allowed) into a console
assembly named `ExecutorScriptN` and run on a worker thread of the game's own Mono runtime.

    Print("Hello");
    var list = new List<int> { 1, 2, 3 };
    Print(list.Sum());

Every script starts with these implicit global usings, so none are needed:

    System, System.Collections.Generic, System.Linq, System.IO, System.Text, System.Threading, System.Threading.Tasks, Executor
    using static Executor.Api

A script may also declare methods, classes and `async` code; the entry point may return `Task` (the host waits for it).

References are the .NET 9 reference assemblies in the payload (`refs/`), so the whole BCL is available. Game assemblies are not referenced at
compile time (a stub assembly for 120 thousand types is not affordable); reach a game type through reflection (`FindType("Name")`,
`AppDomain.CurrentDomain.GetAssemblies()`, `Activator`, `MethodInfo.Invoke`) or `dynamic`. The editor completes game types and members from
the live runtime, and the MCP tools (`MCP.md`) browse them.

Limits of the current implementation:
- One script at a time: submitting while one compiles or runs answers `busy`.
- A running script cannot be killed. It stops cooperatively: loops test `IsStopRequested` or call `Sleep(ms)` / pass `StopToken` (the MCP tool
  `stop_script` sets it); an endless loop that never checks keeps the host `Running`.
- The script thread is not the game's main thread: touch game objects only through `OnGameThread(...)`.
- A compile error is shown in Output and the Error List and the script is not run.

### `Executor.Api` (static, available as `Api.` or bare because of `using static`)

| Member | Meaning |
|---|---|
| `Print(object? value)` | Writes `value.ToString()` (or `null`) as one line of Output. |
| `Print(string? text)` | Writes the text as it is (braces are not interpreted). |
| `Print(string format, params object?[] arguments)` | `string.Format` into one line of Output (two or more arguments). |
| `PayloadDirectory` | Where the payload lives (`Documents\Lepidoptera Executor`); `scripts\` is under it. |
| `StopToken`, `IsStopRequested` | Whether the run this code belongs to was told to stop: in the body of the script, in a task it began (also long after the body has ended), in a callback it left in the game. Asked for by the stop button, by unloading or reloading the script and by the panic key. |
| `Sleep(int milliseconds)` | Sleeps and throws `OperationCanceledException` as soon as a stop is requested. |
| `OnGameThread(Func<T>)`, `OnGameThread(Action)` | Runs the delegate on the game thread (inside `Core.RegisterPreTick`, next frame) and returns a `Task`. Fails with a clear message outside the game. |
| `FindType(string name)` | A type of the loaded assemblies by full or simple name (game assemblies first), or `null`. |
| `OnEveryFrame(string name, Action<float> seconds, Action? onRemoved = null)` | A resident per-frame callback on the game thread; the same name replaces the old one; removed with its cleanup on an exception. Returns an `IDisposable`. |
| `OnEveryFrame(Action<float> seconds)` | The same with a generated name. |
| `OnGameTick(string name, Action<float> seconds, Action? onRemoved = null)`, `OnGameTick(Action<float> seconds)` | The same lifecycle, but called from the game's own `Core.PreTick`: first in the frame, not while the game is paused, `seconds` is the game's delta (the game reports milliseconds). Names are shared with `OnEveryFrame`. Needs the game (`Core`); on the desktop it throws the usual "game thread is not available". |
| `HasFrameCallback(name)`, `RemoveFrameCallback(name)` | Query and remove a callback by name. |
| `PauseFrameCallback(name)`, `ResumeFrameCallback(name)` | Stop and restart calling a callback without cleaning anything up (a script that changed the game keeps its effect while paused). |
| `SetStatus(string? text)`, `SetStatus(string name, string? text)` | A short status line for the task manager (control characters become spaces, 120 characters at most). The first form works only inside a callback, the second anywhere (it returns `false` for an unknown name). Set it when something changes, not every frame. |
| `Dump(object? value, int depth = 2, bool includeNonPublic = false)` | Fields and properties of an object graph as text (cycles, size and unreadable members handled). |

### Shortcuts for the game (`World`, reached bare with `using static Executor.World;`)

| Member | Meaning |
|---|---|
| `Singleton(name)`, `Component(entity, type or name)`, `Components(entity)`, `EntitiesInRange(cm, flags)` | The usual access to the game's models and entities. |
| `NetCall(requestName, message, timeoutMs)` -> `NetReply` (`Message`, `Status`, `ErrorCode`) | Sends a request through the game's `Net.Call`; the net spy and the recording attribute it to the script that sent it. |
| `NewMessage("Aki.Protocol.X", ("Field", value), ...)` | A new protocol message with its fields set. |
| `Await(uniTask)` | Waits for a game `UniTask`; ends on a stop request. |
| `Tags.Id(name)`, `Tags.OfPlayer()`, `Tags.Of(entity)`, `Tags.Has/Add/Remove(tags, id)`, `Tags.Listen(tags, id, exists => ...)` | The gameplay tags (invincible, ...). Changes are written into the recording with the script's name. |
| `Events.Subscribe("AddEntity", argumentTypes, args => ...)` | A listener on the game's `EventSystem`; taken back when the script is unloaded. |

### Build configurations

A script is built with a configuration, chosen in the toolbar combo (or Build > Configuration), by `build_config` over MCP, by a `config` argument of `run_code`, `check_code`, `start_script`
and `reload_script`, or by a comment among the script's first lines, `// config: Debug`.

| | Debug | Release |
|---|---|---|
| IL | not optimized, follows the source line by line | optimized |
| PDB | yes: an exception shows `in god_mode.cs:line 12` for every script frame | no |
| arithmetic | checked, an overflow throws `OverflowException` | wraps around |
| symbols for `#if` | `DEBUG`, `TRACE` | `RELEASE`, `TRACE` |
| `Debug.WriteLine`, `Debug.Assert`, `Assert(...)` | compiled in: the text goes to the Output, a failed assert is an exception of the script (it does not stop the game) | removed by the compiler |

So code between `#if DEBUG` and `#endif` (extra logging, checks, experiments) never reaches a Release build, and neither do the `Debug.*` and `Assert` calls.
Your own configurations are written in `build.config` (Build > Edit configurations; the IDE reads it when it is saved, `build_config` can create, change and delete sections too):

    // build.config
    [Profiling]
    base = Debug                 // start from Debug or Release (default Release)
    define = PROFILE;VERBOSE     // symbols added to the base ones
    undefine = DEBUG             // symbols taken away
    optimize = true
    debug_info = true            // keep the line numbers
    checked = false
    warnings_as_errors = true
    unsafe = true
    nullable = enable            // disable | annotations | enable
    warning_level = 4            // 0 to 4

A line that is not understood is reported with its number (Output after a save, `build_config problems`) and the rest of the file is still used. The selection is kept in
`build_config_selected.txt` of the payload. Preprocessor directives of C# (`#if`, `#elif`, `#else`, `#define`, `#region`, `#pragma warning`, `#nullable`) work as usual, with the symbols of the configuration.

### Starting and stopping a script

The IDE names every run after its tab, so the callbacks and the output of a run belong to that script. **Run** (F5) restarts the script: what the earlier run left in the game
(frame callbacks, watches, rollbacks) is taken out once the new text has compiled, so a script that used to switch itself off on a second run simply starts again.
**Stop** (the red square, Debug > Stop, Shift+F5) stops the script of the active tab as a whole: its running job, its frame callbacks, its watches and its rollbacks. The same is
`stop_script` with a `name` over MCP, and `start_script` starts a script only if it is not running yet.

### Game helpers (game thread only)

`Player`: `Position` (set teleports), `Velocity`, `GravityScale`, `IsCollisionEnabled` (set), `Launch(Vec3, replaceHorizontal, replaceVertical)`, `ViewForward`,
`ViewRight`, `View` (pitch and yaw in degrees), `IsAvailable`, `Character` and `Controller` (assign to `dynamic`). `Input.IsDown(key)` and `Input.WasPressed(key)` take
a key by name, `Keys.NumPad9` (the same set that a bind of the menu and `Keyboard` have), or the name Unreal gives it (`"NumPadNine"`; also the buttons of a gamepad, `"Gamepad_FaceButton_Bottom"`); `WasPressed` is true once per press for every callback that asks, also for a tap that was over before the frame.
`Input.Axis(name)` is how far an axis of the game has moved in this frame (`MouseWheelAxis`, `MouseX`, `MouseY`, `Gamepad_LeftX`). All three hear what the game hears: while the menu or a script has the mouse, ask `Mouse`. `Vec3` is a float triple with `+ - * /`, `Length`, `Normalized`. Outside the game thread they throw
an exception that says so; outside the game they say the game types are missing. Script threads use the invariant culture, so output does not depend on the region.

Output is a queue of at most 4096 lines (older lines are dropped); the IDE drains it every frame.

### Drawing over the game (`Draw`)

`Draw` is a static class for frame callbacks (`OnEveryFrame`, `OnGameTick`); anywhere else it throws a message that says so. Coordinates are screen pixels (0, 0 is the top left,
`Draw.ScreenWidth` by `Draw.ScreenHeight`, the size of the display), colors are ImGui's `0xAABBGGRR` (`Draw.Rgba(r, g, b, a)`, `Draw.WithAlpha(color, a)`, constants `Red Green Blue Yellow Cyan
Magenta Orange White Black`). **What a callback draws is kept until the callback runs again** (its list is emptied at the start of every run), so a callback that draws every frame
animates, an `OnGameTick` callback keeps its picture while the game is paused, and a callback that ends, is removed or is paused takes its picture with it. **By default everything is drawn on the
Direct3D layer**, over the game, normally under the IDE and the menu (those are drawn after it), and takes no input. **The engine Canvas layer only by explicit choice**: `Draw.Layer = DrawLayer.Canvas`
(until the callback sets it back or runs again: every run starts on Direct3D) or `Draw.OnCanvas(() => { ... })` / `Draw.OnDirect3D(() => { ... })` for a block. The Canvas holds a fixed
number of triangles for everybody (8192 a frame) and drops a frame that needs more, so the Executor keeps all scripts together under `Draw.CanvasTriangleBudget` (8100: the frame less 92 for the frame tag, which takes 49 at most) triangles a frame, counted with
the largest costs the backend produces (the same promises as the framework's `overlay::Painter`: a line 8, a rectangle outline 32, a filled rectangle 2 or 40 when rounded (up to 156 with a radius of 30 and more), a rounded outline 96 and more, a circle outline 96 or 144 when its thickness is not a whole number, a filled
circle 72, a glyph 2; a polyline segment 8, a filled polygon 3 a point, an ellipse 4 a segment outlined (6 when the thickness is not a whole number) and 3 filled, a gradient 2) and drops the commands that do not fit, in the order they were drawn. What the last frame spent and dropped is in `Lepidoptera_ExecutorWords` 13 (triangles) and 14 (dropped
commands). On the Canvas the text uses the default font (Latin, Cyrillic, Greek; no Chinese), the Direct3D layer uses the editor font.

**Why the frame is not let over the limit, and what the Canvas costs.** The frame tag rides on the Canvas frame: it is how the Direct3D interface (the menu, the IDE) knows which game frame it belongs to. A Canvas frame over its limit is
dropped whole with its tag, and the Canvas keeps showing the last frame it took, with the old tag; the interface was then drawn from a frame several frames old and moved once in eight frames (measured: `behind` 6, the menu at a few frames
a second while the game ran at 35). The Direct3D sink therefore sends a frame with the tag alone when the Canvas refuses one (`canvas_tag_only` of `Lepidoptera::DxStats`), and the budget above keeps scripts from getting there at all. The
limit itself is not an engine limit that was found: a test build with 25 000 triangles to the frame (the CMake option `EXECUTOR_TEST_FRAME_TRIANGLES`) took them without a failure. What it costs is game thread time that grows in step with the
number of triangles, also for a frame that is dropped (the conversion of the geometry is paid either way): measured in the world, at 32 fps with nothing on the Canvas, a script that filled the Canvas with circles of 24 pieces gave
10000 triangles asked 31-32 fps, 15000 28-29 fps, 20000 25 fps, 25000 22-23 fps. "Asked" counts 24 triangles to a circle; the anti-aliased edge made the framework count about 2.9 times as many (8000 asked were 23 359 triangles), so
the real numbers are that much larger. Direct3D has no such limit; draw the many things there.

| Member | Meaning |
|---|---|
| `Line(x1, y1, x2, y2, color, thickness = 1)`, `DashedLine(x1, y1, x2, y2, color, thickness, dash = 6, gap = 4)` | A line, a dashed line. |
| `Rect(x, y, width, height, color, thickness = 1)`, `FillRect(x, y, width, height, color, rounding = 0)` | A rectangle outline and a filled one. |
| `Rect(x, y, w, h, color, thickness, rounding, corners = All)`, `FillRect(x, y, w, h, color, rounding, corners)` | The same with the rounded corners of choice (`Corners`: `TopLeft`, `TopRight`, `BottomLeft`, `BottomRight`, `Top`, `Bottom`, `Left`, `Right`, `All`). |
| `RectGradient(x, y, w, h, topLeft, topRight, bottomRight, bottomLeft)`, `VerticalGradient(x, y, w, h, top, bottom)`, `HorizontalGradient(x, y, w, h, left, right)` | A rectangle blended between colors. |
| `Circle(x, y, radius, color, thickness = 1, segments = 0)`, `FillCircle(x, y, radius, color, segments = 0)` | A circle outline and a filled one; `segments` 0 lets the backend choose. |
| `Ellipse(cx, cy, rx, ry, color, thickness = 1, rotation = 0, segments = 0)`, `FillEllipse(cx, cy, rx, ry, color, rotation = 0, segments = 0)` | An ellipse, turned by `rotation` radians. |
| `Triangle(...)`, `FillTriangle(...)`, `Quad(...)`, `FillQuad(..., isConvex = true)` | Shapes through three and four points (x1, y1, x2, y2, ...). |
| `Ngon(cx, cy, radius, sides, color, thickness = 1, rotation = 0)`, `FillNgon(cx, cy, radius, sides, color, rotation = 0)` | A regular polygon. |
| `Polyline(points, color, thickness = 1, isClosed = false)`, `FillPolygon(points, color, isConvex = true)` | A line through points, a filled polygon (`ReadOnlySpan<float>` of x, y pairs, up to 4096 points; concave polygons are triangulated). |
| `Bezier(x1, y1, c1x, c1y, c2x, c2y, x2, y2, color, thickness = 1, segments = 0)`, `BezierQuad(x1, y1, cx, cy, x2, y2, color, thickness = 1, segments = 0)` | Cubic and quadratic curves. |
| `Arc(cx, cy, radius, from, to, color, thickness = 1, segments = 0)`, `FillPie(cx, cy, radius, from, to, color)`, `FillArcBand(cx, cy, inner, outer, from, to, color)` | An arc, a pie slice, a piece of a ring (angles in radians, 0 is to the right, positive turns clockwise on the screen). |
| `Text(x, y, text, color, size = 15, centered = false, shadow = true)` | Text in the font of the layer (Direct3D: the editor font with Latin, Cyrillic and Chinese; Canvas: the default font, no Chinese); `centered` centers it on the point; lines break at `\n`; at most 1000 characters. |
| `Text(x, y, text, color, size, horizontal, vertical = Top, shadow = false, outline = false)` | The same with the point on the text of your choice (`HorizontalAlign` Left/Center/Right, `VerticalAlign` Top/Middle/Bottom); `outline` draws a dark rim. |
| `MeasureText(text, size = 15, layer = Direct3D)`, `MeasureTextHeight(text, size)`, `WrapText(text, size, maxWidth, layer)` | The width of a text as the backend draws it (exact for Latin, Cyrillic and Greek once the font is measured, an estimate for the rest), its height, the text cut into lines of a width. |
| `Image(texture, x, y, width, height, tint = White, rounding = 0, corners = All, u0, v0, u1, v1)` | A picture of a `Texture`, with a tint and the part of it that is shown. Direct3D only: on the Canvas it is dropped (and counted as dropped); draws nothing before `texture.IsReady`. |
| `PushClip(x, y, width, height)`, `PopClip()`, `Clip(x, y, width, height, action)` | Narrows what the following commands draw to the part inside the rectangle, until `PopClip` (clips nest; what a run leaves pushed is taken back at its end). **Each layer has its own clip**: a clip pushed while `Layer` is Direct3D does not touch the Canvas and the other way round. `Clip` does it around a block. |
| `Layer`, `OnCanvas(action)`, `OnDirect3D(action)` | The layer of the commands that follow (`DrawLayer.Direct3D`, the default, or `DrawLayer.Canvas`), or of a block that is drawn with it. |
| `WorldToScreen(Vec3 world, out x, out y)` | The screen position of a world point; `false` when it is behind the camera or the camera is not available (no world yet). |
| `WorldLine(from, to, color, thickness)` | A line in the world, cut at the camera plane. |
| `WorldBox(center, halfSize, color, thickness)` | The twelve edges of an axis aligned box (`halfSize` is half of width, depth and height). |
| `WorldRect(center, halfSize, color, thickness)` | The flat rectangle on the screen that holds the box, as ESP boxes are drawn; nothing when a corner is behind the camera. |
| `WorldCircle(center, radius, color, thickness, segments = 36)` | A ring lying flat around the center (8 to 96 segments). |
| `WorldText(world, text, color, size, centered = true, shadow = true)` | Text at a world point. |

The `World*` methods work in the space of `Player.Position` and the camera. Entities keep their own position in another, origin-shifted space (`BaseActorComponent.ActorLocationProxyNoUpdate`):
add `Player.Position - <the player's own ActorLocationProxyNoUpdate>` to them (`esp.cs` does). The projection is UE's (horizontal field of view of the final camera, read once per frame from
`CharacterCameraManager`: `GetCameraLocation`, `GetCameraRotation`, `GetFOVAngle`, with its roll). Limits: a callback holds 128 KB of commands (about 4600 lines), all callbacks together 256 KB; of a
callback that does not fit whole the commands up to the limit are drawn, the rest is dropped and counted (and said once in the output), never an error. Text is drawn and measured in sizes from 1 to
512; a circle or an ellipse has at most 64 segments. At most 32 clips nest on a layer: one that is refused does not disturb the ones around it. Non-finite and absurd coordinates are dropped. `Vec3.Dot` is there for your own math.

How it travels: the managed side joins the lists of all callbacks into one block of unmanaged memory after every frame pump (revision, byte count, command count, then 4 byte aligned records: a
header of kind and size and the payload; the top bit of the kind marks the Canvas layer); the native side copies it when the revision changes, checks every record and draws the Direct3D ones with ImGui's draw
list in a window named `[DX] script overlay` and the Canvas ones on the background draw list, under the budget.


### Tabs in the NieR menu (`Nier`)

The NieR menu renders a YoRHa Master-Detail interface (left categorized module roster with search/filter, right framed YoRHa Dossier for the selected module, Classic Parchment & Bunker Dark themes, Top/Left/Right tab bar). The C++ layer provides the engine; C# scripts or a unified Hub project declare all tabs, sections, modules, settings and notifications.

    var tab = Nier.Tab("Combat", NierIcon.Crosshair, order: 10);                  // ordered tab; same name across scripts merges into one tab
    tab.Section("Offense");                                                       // roster section header
    var aura = tab.Feature("Kill aura", "Hits every monster around you", badge: "K");
    aura.Section("Targeting & Power");                                            // dossier sub-section divider
    var radius = aura.Slider("Radius", 2000f, 100f, 10000f, 100f);
    var shield = aura.Checkbox("Shielded");
    var mode = aura.Combo("Mode", 0, "Fast", "Slow");                             // or aura.Radio(...)
    var key = aura.Bind("Toggle key", 'K', NierBindMode.Toggle);                  // native keybind capture; key.WasPressed() / key.UnrealKeyName
    var tint = aura.Color("Accent", 0xFFC8553Du, 0xFFDAD4BCu, 100f, 0, "Static", "Pulse");
    var status = aura.Readout("Status", "idle", active: false);                   // read-only live telemetry row
    var (rescan, reset) = aura.ButtonPair("Rescan", OnRescan, "Reset", OnReset);  // two bracket buttons in one row
    Nier.Notify("COMBAT HUB READY");                                              // a notice in the menu, or over the game while it is hidden

| Member | Meaning |
|---|---|
| `Nier.Tab(name, icon, order)` | Creates/gets a tab (`NierIcon`: Crosshair, Chevrons, Eye, Hexagon, Stack, Compass, Scroll, Gear, Spark, Wheel). Optional `order > 0` fixes tab order. `tab.Remove()` removes it. |
| `Nier.Theme`, `Nier.Placement`, `Nier.IsOpen`, `Nier.ActiveTabIndex` | Live bidirectional menu controls (`NierTheme`: Parchment / Bunker; `NierPlacement`: Top / Left / Right). |
| `Nier.Notify(msg)`, `Nier.SelectTab(name)`, `Nier.SetToggleKey(key, label)` | Posts a notice (a band across the menu; while the menu is hidden, a window over the game that the player can move), switches active tab, or rebinds the menu toggle key + chrome label. |
| `tab.Section(name)` | Non-interactive YoRHa section header in the left module roster. |
| `tab.Feature(name, description, isOn, badge)`, `tab.Group(...)`, `tab.Row(name)` | Switch module (with optional roster/dossier badge, settable via `feature.Badge`), settings group, or inline row. |
| `feature.IsOn`, `feature.Badge`, `feature.IsBadgeLit`, `feature.OnToggle(Action<bool>)`, `feature.Remove()` | Switch state, dynamic badge, whether it is filled (a key whose function is active, say) or outlined, toggle callback, and removal. |
| `feature.Section(name)`, `Readout(name, value, active)` | Dossier sub-section header and read-only status/telemetry row (`Value`, `Active`). |
| `feature.Checkbox`, `Slider`, `Combo`, `MultiCombo`, `Radio`, `Text`, `Button`, `ButtonPair` | Interactive widgets (`Value`, `Mask`/`IsSelected(i)`, `WasClicked()`, `OnChanged`, `OnClick`). |
| `feature.Slider(name, value, min, max, step, maximumText)` | With a `maximumText` that text stands instead of the number while the slider is at its maximum: `Slider("Range (m)", 100f, 0f, 505f, 5f, "Any Distance")`. `Value` is the maximum all the same. |
| `slider.IsAtMaximum`, `slider.IsAtMinimum` | The slider stands at one of its ends. What that means ("no limit", "off") is up to the script: `float range = slider.IsAtMaximum ? float.MaxValue : slider.Value;` |
| `choice.SetItems(items)` | Another list for a `Combo` or a `Radio` that is in the menu already (a file was added, say). The chosen item stays chosen wherever it stands now; when it is gone, the first one is. |
| `multi.ItemConfig(index, color, alpha, hasColor, colorLabel)` | What a right click on an item of a `MultiCombo` opens: its color (`Color`), a second one (`SecondaryColor(label, color, alpha)`) and up to eight `Checkbox(name, on)` and `Slider(name, value, min, max, step, maximumText)`. |
| `feature.Bind(name, key, mode, allowed)`, `feature.Color(name, ...)` | Native YoRHa keybind capture, `feature.Bind("Toggle key", Keys.NumPad7)` (`Key`, `Mode`, `KeyName`, `UnrealKeyName`, `WasPressed()`, `IsDown()`) and dual-HSV + alpha color picker (`Primary`, `Secondary`, `Alpha`, `Mode`). |

What a script sets is what the player sees at once; what the player sets is what `Value` returns at once (the widget points at the very memory the script reads), so a frame callback reads the values with zero copying. `OnToggle`, `OnChanged` and `OnClick` run on the game thread, isolated per script. Everything a script declared is cleaned up on unload/reload/panic while keeping the player's values in memory for the next run, and the native UI preserves active tab, selected module and scroll positions across reloads by stable name hash.

Limits: 15 script tabs (+1 Executor tab = 16), 64 entries per tab, 48 widgets per card, 32 items per list, 255 bytes per name, 240 bytes of UTF-8 per text or readout and 192 per notice (longer ones are cut between two characters), 2047 value slots and 255 text/readout slots, 64 KiB for the whole menu (cards beyond it are not shown, and it is said in the output).

A handle whose card was removed or declared again leads nowhere: reading it gives zeros and empty texts, writing does nothing. `WasClicked()` keeps a press until it is asked for, also from a script that asks now and then from its own thread; a button with `OnClick` gives its presses to that.

How it travels: the managed side keeps the model and publishes the binary schema + control commands into the shared block after the input state (`DrawChannel.MenuOffset`; layout in `Menu/MenuLayout.cs` and `native/ui/ScriptMenu.h`). `nier_menu.cs` (in the scripts folder) is a small example.

### Windows over the game (`Nier.Window`)

For what a script has to tell while the menu is closed: a status, a list, a progress. The executor draws the window in the style of the menu, animates it and keeps the place the player gives it; the script
says what is in it.

    var window = Nier.Window("my status", "My script", NierPlace.TopRight(24f, 200f));  // the name keeps the place, the title may be empty
    window.Show(                                                                        // the whole content; every frame is fine, nothing happens when nothing changed
        NierRow.Line("Walking to the goal", "128 m"),                                   // a text and a value at the right end; a long text takes up to three lines
        NierRow.Progress("Step 3 of 7", 0.43f, "43 %"),
        NierRow.Line("Noclip", "V", NierTone.Bright, key: "noclip"),                    // Bright: at work (filled square), Dim: waiting (hollow one)
        NierRow.Button("Skip this step", key: "skip"));                                 // there while the menu is open
    window.OnClick(key => { if (key == "skip") Skip(); });

| Member | Meaning |
|---|---|
| `Nier.Window(name, title, place, minimumWidth)` | The window of that name, empty. `NierPlace`: `TopLeft`, `TopCenter`, `TopRight`, `BottomLeft`, `BottomCenter`, `BottomRight` with the distance from that corner, until the player moves it. |
| `window.Show(rows...)`, `Show(List<NierRow>)`, `Clear()` | What it shows from now on. Without rows it is not drawn over the game. |
| `window.IsVisible`, `Title`, `Remove()` | A window that is not visible is not there at all, not even to be placed. |
| `window.OnClick(key => ...)` | A press on a `NierRow.Button`, on the game thread. |
| `NierRow.Line`, `Section`, `Progress`, `Button` | The rows. One with a `key` is the same row from one `Show` to the next: a new one slides in, one that is gone slides out. |
| `NierTone` | `Normal`, `Dim`, `Bright`, `Signal` (the red of the menu). |

While the menu is open every window is shown with brackets around it, also an empty one: the player drags it (it catches at the margins and the middle of the screen), the right button brings it back to
where the script put it. The places are in `windows.cfg` in the payload folder. The windows of a script go with it. Limits: 15 windows, 48 rows each, 48 bytes for a name, a key and a value, 160 for a text.

### Input for scripts (`Mouse`, `Keyboard`, `Clipboard`, `Texture`)

A window that only shows something is a `Nier.Window` (above). Windows, menus and text fields of another kind the script draws itself with `Draw`; these classes give it the input and the pictures for them. The executor provides the two layers to draw on, this input, the
measure of the font and the textures, and nothing else: there are no widgets for them.

**The mouse and the keyboard exist while the framework shows its UI**: the menu (NumPad `*`), or a script's own request. `Mouse.Open(capture)` asks for it without the menu (the cursor appears, the
mouse and the keys are read), `Mouse.Close()` gives it back, and the player closes it with the menu key too (`Mouse.IsRequested` is false after that, `Open` asks again). **What the game keeps from the
player meanwhile is the script's setting** (`InputCapture`, flags): `Clicks` (the clicks and the wheel do not reach the game), `Camera` (the camera and the ordinary keys stop), `Keyboard` (the game gets
no keys at all: for a text field); `All` is the default, `None` lets everything through (the input still reaches the script). Read it in an `OnEveryFrame` callback; it is one state for the frame.

| Member | Meaning |
|---|---|
| `Mouse.IsOpen` | The framework shows its UI: the rest is valid only then. |
| `Mouse.X`, `Mouse.Y` | The position in the pixels of `Draw` (-1 while not open). |
| `Mouse.IsDown(button = 0)`, `WasPressed`, `WasReleased` | Button 0 left, 1 right, 2 middle; went down / went up in this frame. |
| `Mouse.Wheel`, `Mouse.WheelHorizontal` | The wheel since the last frame, in notches. The buttons and the wheel arrive also while the game steers the camera with the mouse; the position stands still then. |
| `Mouse.IsOver(x, y, width, height)` | The position is inside the rectangle. |
| `Mouse.Open(capture = All)`, `Close()`, `IsRequested` | Ask for the input, give it back. The request belongs to the script that made it: it is taken back, with the cursor shape, when that script is stopped or reloaded. |
| `Mouse.Cursor` | The cursor while the mouse is open. `MouseCursor.Game` (the default) draws nothing and leaves the cursor to the game, which frees its own while ALT is held and which the system draws at the speed of the display. Any other value (Arrow, Text, Hand, Resize..., NotAllowed) is a cursor drawn in the frame: it trails the mouse by several engine frames (see the note on latency below). Stays until set again. |
| `Keyboard.Typed` | What was typed since the last frame, as text (the layout and the shift of the player are in it). |
| `Keyboard.IsDown(key)`, `WasPressed(key)`, `WasTyped(key[, out modifiers])` | `Keys`: letters, `D0`..`D9`, `NumPad0`..`NumPad9`, `F1`..`F12`, the arrows, `Home`, `End`, `Backspace`, `Enter`, ... `WasTyped` also counts the repeats while the key is held (for editing keys) and tells the modifiers. |
| `Keyboard.IsCtrlDown`, `IsShiftDown`, `IsAltDown` | The modifiers. |
| `Clipboard.Text` | The text clipboard of Windows (get and set). |
| `Texture.FromRgba(width, height, rgba)`, `Texture.Load(path)`, `Texture.Decode(bytes)` | A picture for `Draw.Image` (PNG, JPEG, BMP, TGA, GIF's first frame, PSD, PNM); made by the native side a frame or two later (`IsReady`, `IsFailed`); up to 4096 pixels on a side, 256 at once; `Dispose()` gives it back, and it goes when the script is unloaded. |

**Latency.** Whatever is drawn in a frame (the menu, the IDE, a script's window, a drawn cursor) is on the screen exactly when the picture of that game frame is: the overlay is tied to the image it belongs to (so
that boxes drawn over the game never slide off what they mark), and it has therefore the latency of the game's own picture, the time from reading the mouse to the frame on the screen (the game thread, the render
thread, the GPU, the swap chain's queue, the display). The system cursor is drawn by the display itself and has none, which is why anything drawn in the frame seems to trail it. This is the game's pipeline, not the
executor's (measured: the mouse reaches the UI a frame after it moved, the UI frame costs under a millisecond, and a ring drawn at the system cursor read in the same frame trails it as much as the UI does); it is
not compensated for (a guess ahead depends on the frame rate and overshoots), and it is shortened where it is made: the low latency mode of the driver, a frame limit under the refresh rate, no vertical sync.
`MouseCursor.Game` is the default because the cursor is the one thing that does not have to be drawn in the frame.

Examples: `ret_on_stack.cs` is a window that the script draws and drags by its title while ALT is held.

### Source of the game's code (`GameSource`)

```csharp
string text = await GameSource.OfTypeAsync("Aki.Game", "BattleUiSet");          // a type by its full or simple name
string same = await GameSource.OfTypeAsync(typeof(BattleUiSet));
string one = await GameSource.OfMethodAsync(method);                            // a MethodBase, or OfMemberAsync(assembly, 0x06000123)
foreach (MemberEntry member in await GameSource.MembersAsync("Aki.Game", "BattleUiSet")) Print(member.Describe());
IReadOnlyList<string> types = await GameSource.FindTypesAsync("Aki.Game", "Teleport", limit: 50);
```

Decompiled C# of what is in memory, with the engine of the `decompile` tool. Nothing blocks, not even on the game thread: every call is a task, several run side by side, and one ends with the `CancellationToken` it was given
(without one: when the script is stopped). `OfMembersAsync(assembly, tokens)` gives a `DecompileResult` for each token; everywhere else what cannot be decompiled (no such assembly or type, an ambiguous name, more code than the
limits allow) is a `DecompileException` that says why.

### Native hooks (`Hooks`)

A native function of the game or of the engine can be redirected to a detour of the Executor (the vendored MinHook 1.3.4, BSD-2: `third_party/minhook`; its operating system calls go through a table
that first-party code fills from the kernel32 exports resolved by hash, so the image still has no imports). The redirection lands in a generic assembly thunk (`native/hooks/HookThunks.asm`, MASM)
that saves everything a call carries: the integer registers rcx, rdx, r8, r9, the vector registers xmm0 to xmm3 and eight stack arguments. The dispatcher counts the call, records the arguments,
can patch them, and then runs the original through the trampoline, skips it, or replaces its results (rax and xmm0). A script does not run inside the detour (it runs on whatever thread calls the
function): it reads the records and changes the behaviour from its own frame callbacks.

| Member | Meaning |
|---|---|
| `Hooks.ModuleBase(name)`, `Hooks.ExportAddress(module, function)` | Base address of a loaded module (`"Client-Win64-Shipping.exe"`, found in the loader list by hash, case folded), 0 when it is not loaded; the address of a function that a module exports (`("kernel32.dll", "GetTickCount64")`, forwards followed), an exception when there is none. |
| `Hooks.Install(address, argumentCount = 4)`, `Hooks.InstallRva(module, rva, argumentCount = 4)` | Hooks the function and returns a `NativeHook` that observes (counts and records). Throws with the reason when the engine refuses (not executable, first bytes cannot be moved, already hooked, all slots in use). |
| `Hooks.List()`, `Hooks.RemoveAll()` | The hooks and removal of all of them. |
| `hook.Calls`, `hook.IsEnabled`, `hook.ToString()` | Number of calls, state, mode/results/patches as text. |
| `hook.Recent(limit)` | The newest calls first, at most 32 are kept: `Sequence`, `ThreadId`, `Arguments` (12 values: the four integer registers, then the eight stack arguments), `Vectors` (the low 64 bits of xmm0 to xmm3), `Float(i)` and `Double(i)`. |
| `hook.Observe()` | The original runs (this is how a hook starts). |
| `hook.Skip(value)`, `SkipFloat(f)`, `SkipDouble(d)` | The original is not called; the integer or pointer value (rax) or the float or double (xmm0) is returned in its place. |
| `hook.ReturnInstead(value)`, `ReturnInsteadFloat(f)`, `ReturnInsteadDouble(d)` | The original runs and its result is replaced. |
| `hook.Patch(argument, value)`, `PatchFloat(position, f)`, `PatchDouble(position, d)`, `hook.ClearPatches()` | Replaces an argument before the original runs: `Patch` an integer or pointer argument 0 to 11 (4 to 11 are on the stack; a float or double there is its bits), `PatchFloat` and `PatchDouble` the float or double at position 0 to 3. |
| `hook.Enable()`, `hook.Disable()`, `hook.Record(bool)`, `hook.Remove()` | Switch the redirection and the recording (leave recording off for functions that are called thousands of times a second), restore the function. |

The position of an argument decides where it is: argument n (0 to 3) is in the integer register n or in the vector register n, depending on its type, the following ones are on the stack. Limits: at
most 12 arguments, no structures passed by value in registers, no x87 values (the x64 Windows convention has none), 32 different addresses per session (a removed hook is retired, not freed: the
engine keeps its disabled hook and trampoline, because a thread can be caught on the last instruction of a trampoline when the hook is switched off and the engine cannot move it from there;
hooking the same address again reuses the slot, and only when all 32 slots hold different addresses the oldest retired one is really freed), and the function has to start with at least five bytes
that can be moved. A change of the mode or of a patch is seen by the next call; a call that runs while it changes sees the old or the new setting. The thunk has no unwind information (the image is
manually mapped): a structured exception thrown through a hooked function cannot be unwound through it. A hook stays until it is removed; the panic key removes the hooks together with the frame
callbacks. Hooking an address from another build of the game crashes the game: take addresses from a disassembly of the build that is running. The MCP tools `list_native_hooks` and
`remove_native_hook` show and remove them.

The command interface between the managed and the native side (`native/hooks/HookService.h`) is plain text through a function pointer that the native side passes to `Entry.SetHookBridge`; the
host test `LepidopteraExecutorHookTest` hooks functions of its own process (every mode, integer, float, double and stack arguments, patches, a full pool, removal and re-installation under running
threads, removal from inside the hooked function, a function that cannot be restored, stop and restart). `LepidopteraExecutorMonoHostTest` does it from a script, on a real Mono without the game
(see `EXECUTOR_MONO_DIR` in `CMakeLists.txt`).

Switching a hook stops the other threads of the game for a moment, and so does the garbage collector of Mono. So that the two never stop each other for good, the thread that switches counts as inside the
runtime for that time (`native/mono/UnsafeRegion.h`), and the collector waits for it. A call works with one setting of the hook as a whole: also in the moment a hook is changed or removed it returns
either what the hook was set to or what the function itself returns.

### Method hooks (`MethodHook`)

A managed method of the game can be hooked so that your code runs inside every call, on the thread that calls it (the game thread for almost everything), instead of a script that asks the game
again and again every few frames. The compiled code of the method is redirected (the same MinHook engine, a plain detour without the register thunk: `native/hooks/DetourTable.cpp`) to a replacement
that the Executor generates with System.Reflection.Emit (`ReplacementEmitter`): a static method with the signature of the target, `this` first. It calls the handlers and the original (through the
trampoline, by `calli` with the managed convention), so registers, the stack and exceptions are those of an ordinary call: an exception of the original passes through untouched, and the stack stays
managed from the caller to the original. The address of the code is `RuntimeHelpers.PrepareMethod` plus `GetFunctionPointer` (the runtime of the game returns the compiled code itself).

| Member | What it does |
| --- | --- |
| `MethodHook.Install(method, before, after, arguments)`, `MethodHook.Install(type, "Name", ...)` | Hooks the method (a `MethodBase`, or the one method that the type declares with this name; `".ctor"` for the constructor) and returns the hook. `before` runs before the original, `after` after it, `arguments: true` boxes the arguments for the handlers (without it nothing is allocated for them). Throws with the reason for a method that cannot be hooked. |
| `call.This`, `call.Method`, `call.ThreadId` | The object (null for static methods and for methods of structures), the method, the calling thread. |
| `call.Argument(i)`, `call.Argument<T>(i)`, `call.SetArgument(i, value)` | The arguments from 0 (`this` is not counted); a change is what the original gets (the type is checked). By-reference parameters and spans are passed on and not captured; a pointer, also one to a function, is an `IntPtr`. |
| `call.Skip(result)` | In `before`: the original is not called and the caller gets `result` (null = the default of the return type; for a method that returns nothing too). `after` handlers do not run for a skipped call. |
| `call.Result` | In `after`: what the original returned; assign another value to replace it. |
| `hook.Calls`, `hook.IsActive`, `hook.Error`, `hook.Method`, `hook.Owner` | The count of calls the hook's handlers took part in; `Error` is why a handler that threw switched the hook off (the game never sees that exception). |
| `hook.Remove()`, `MethodHook.Active()` | Takes the hook off (the last hook on a method restores its code) and lists the hooks that are on. Hooks are removed when their script is unloaded, by the panic key and by `Hooks.RemoveAll()`. |

Several hooks may sit on one method (their handlers run in installation order; a call keeps the hooks it began with, one that is installed meanwhile takes part from the next call on); a call made inside a handler is not observed (no recursion into the hooks). Refused: generic methods and methods of
generic types (the shared code takes a hidden argument), abstract methods, methods without a managed body (native, runtime, internal calls), methods that return by reference or return a span, methods of a structure that
return a structure too large for a register, the runtime library and the Executor's own code (the machinery runs on them), at most 255 different methods per session. A virtual method is hooked by its own body: hook the override you mean. A method that the JIT
copied into its callers (a tiny method, a property getter) is not seen from those callers: check `hook.Calls` after installing. The native engine refuses a method whose first instructions cannot be
moved (shorter than five bytes of code); the error says so. Replacements and trampolines are never freed (a thread can be inside either when a hook is removed); neither is part of the image, so
they outlive the native service when it stops. The managed side is checked against the real runtime by the smoke test (`MethodHookCheck`: arguments, results, `Skip`,
exceptions, structures, enums, nullables, pointers, several hooks, four threads), the native side by `LepidopteraExecutorHookTest` (`plainDetours`).

### Shaders of your own (`Shaders`)

What the game draws can be drawn with a pixel shader of a script (Direct3D 12). [SHADERS.md](SHADERS.md) is the guide, with a whole example; this is the reference. A patch names a pixel shader of the game by its digest; the mesh, its animation, the buffers and textures, the place in the
frame and all that comes after (anti-aliasing, bloom, tone mapping) stay the game's. When the patch goes, the game draws as before.

```csharp
long before = Shaders.PipelineCount;                       // which shader is it? have the thing drawn, then look at what the game has made for it
mesh.SetMaterial(0, material); await Task.Delay(500);
foreach (GamePipeline made in Shaders.Pipelines(before)) Print(made);

ShaderBuild build = await Shaders.CompileFile(path);       // HLSL; or the bytes of a shader that was compiled elsewhere
if (!build.Succeeded) { Print(build.Errors); return; }     // metal.hlsl(12,5): error: use of undeclared identifier 'colr'
ShaderPatch patch = Shaders.Patch("6760C21516B7A79993E835C084433384", build.Code);
Print(patch.State);                                        // ShaderPatchState { Pipelines = 1, Patched = 1, Failed = 0, Error = 0, Uses = 812 }
patch.Update(build.Code, depthTest: ShaderDepth.GreaterEqual);   // another shader or other states, at once
```

| Member | Meaning |
|---|---|
| `Shaders.PipelineCount`, `Shaders.Pipelines(after)` | The number of the newest graphics pipeline the game has made, and those after a number, oldest first (256 at a time, the last 2048 are kept): digests and sizes of both shaders, the number of images drawn into, formats, depth test, culling, blending. |
| `Shaders.CanCompile` | Whether the compiler is there. It is not installed with the Executor, since only people who write shaders need it: unpack `LepidopteraExecutor-modding.zip` of the release into the payload folder. |
| `Shaders.CompileFile(path, options)`, `Shaders.Compile(source, options)` | A task that compiles HLSL in a process of its own, off the calling thread; it ends with the script. The `ShaderBuild` has `Succeeded`, the `Code` for `Patch`, `Errors` as a text, all `Messages` (`File`, `Line`, `Column`, `IsError`, `Text`) and `IsFromCache`. A text with an error is no exception; a missing file or a missing compiler is. |
| `ShaderBuildOptions` | `Entry` (`main`), `Profile` (`ps_6_0`), `Defines` (`"NAME"` or `"NAME=value"`), `IncludeFolders`, `UseCache` (results are kept in `shader_cache` of the payload folder, by the text, its includes, the options and the compiler). |
| `Shaders.Patch(digest, pixelShader, depthTest, depthWrite, cull)` | Draws with these bytes wherever the game draws with the pixel shader of the digest; without bytes only the states change. Throws with the reason for bytes that are no signed container, and when another script has the digest; the same script takes the place of its own patch. |
| `patch.Update(pixelShader, depthTest, depthWrite, cull)` | Another shader or other states; what is not given is the game's own again. |
| `Shaders.Patch(digest, pixelShader, pass)`, `patch.Update(pixelShader, pass)` | The same with a `ShaderPass`: `DepthTest`, `DepthWrite`, `Cull`, `Blend` (`Off`, `Over`, `Add`), and with a `Layer` also `Color` and `Depth` (`Game`, `Layer`, `None`), `Image` and `ReadsLayer`. |
| `Shaders.CreateLayer(images, format, keyWidth, keyHeight)` | Up to four images and a depth buffer of the script's own, see below. Four in the process; removed with the script. |
| `patch.State` | `Pipelines` of the game with this shader that are known, how many are `Patched`, how many the device refused (`Failed`, with the HRESULT in `Error`), and how often the game has chosen a patched one (`Uses`). |
| `patch.Remove()` | Gives the drawing back to the game. Done when the script is unloaded and by the panic key. |
| `Shaders.DigestOf(bytes)` | The digest of a compiled shader. |

A shader can also be compiled outside of the game: `dxc -T ps_6_0 -E main -Fo own.dxil own.hlsl` (the output of the older fxc is refused beside the game's shaders). It gets what
the game's own shader got: the outputs of the game's vertex shader as inputs, constant buffers and textures at the same registers. A shader that asks
for more is refused by the device, and the game's stays. Patch before the game draws with the shader for the first time: the pipelines of a digest are remembered from its first patch on, and for an earlier one the
material has to change a render state (two-sided, for example) so that the game makes a new pipeline. A digest belongs to one shader and not to one object: use a material that nothing else has, or a number the
shader can read (`SetCustomPrimitiveDataVector4`), to tell objects apart. It changes with an update of the game. How it works is described in [SHADERS.md](SHADERS.md).

A **layer** is a place of the script's own to draw into. With the layer's depth buffer a body hides only itself and not behind the scene; into an image of the layer it can leave a mark that a later
shader reads. So a script knows, pixel by pixel, which part of a body is in the open:

```csharp
ShaderLayer layer = Shaders.CreateLayer(images: 1, keyWidth: 61, keyHeight: 7);
Shaders.Patch(first, mark, new ShaderPass { Layer = layer, Color = ShaderTarget.Layer });                                  // by the game's depth: a mark in image 0
Shaders.Patch(second, coat, new ShaderPass { Layer = layer, Depth = ShaderTarget.Layer, ReadsLayer = true });              // by its own depth, on the picture; reads the mark
```

The images are as large as the part of the screen the game draws into and empty at the beginning of every frame; they exist from the frame after the first patched draw on (`layer.State.Generation` is no
longer 0). To read them, make a texture of the game with exactly the key size then (`UKismetRenderingLibrary.CreateRenderTarget2D(world, 61, 7, ...)`, a size nothing else has) and give it to a texture
parameter of the reading material: in the shader, `Texture2DArray` at the register of that texture is the layer. When `Generation` changes (another resolution), make the texture again. The order in which
the game draws translucent things is that of `SetTranslucentSortPriority`.

### The task manager

Every callback registered with `OnEveryFrame` or `OnGameTick` is a task: an id, a name, a kind (`frame` or `tick`), a state (`running`, `paused`), the number of ticks, the average and
maximum time of one tick in microseconds (a callback that eats the game's time shows up here), and the status text from `SetStatus`. The last 12 callbacks that ended
are kept with the reason (`removed`, `replaced by a new registration of the same name`, `removed after an error: <exception>`). The same table is in the IDE (View, Tasks, with
Pause, Resume, Remove per task, Pause all, Resume all, Remove all and Stop script for the running script) and in the MCP tool `list_frame_callbacks`. In the game, Ctrl+Shift+Tilde (the `~` key) removes
every callback at once (the panic key; it switches itself off when the game's input is not available). End would end ue5hook and Ctrl+Shift+Escape is Windows' Task Manager, hence Tilde.
Another combination goes into `panic_key.txt` in the payload folder as 2 to 4 Unreal key names joined by `+`, for example `LeftAlt+LeftControl+F9` (every key but the last must
be held, the last one is the press; the file is read once per game start). `Entry.Tasks()` returns the table as text (rows `H` host,
`C` callback, `E` ended, tab separated, sanitised) and `Entry.TaskCommand("pause 3" | "resume 3" | "remove 3" | "pauseall" | "resumeall" | "removeall" | "stopscript")` acts on it.

## 2. The host, `Executor.Entry` (static, called from the native side)

All parameters and results are strings so that the native bridge needs nothing but string calls.

| Method | Returns |
|---|---|
| `Start(payloadDirectory)` | `started`, or `already started`. Loads Roslyn lazily; runs a warm-up script. |
| `Submit(source)` | `queued`, `busy` or `not started`. Compiles and runs. `source` starting with `@name` runs `scripts\name.cs`. |
| `Check(source)` | Same as `Submit` but compiles only (diagnostics are produced, nothing runs). |
| `Poll()` | New Output lines joined by `\n`, empty when none. |
| `Status()` | `NotStarted`, `Idle`, `Compiling` or `Running`. |
| `Diagnostics()` | `version<TAB>compileMilliseconds<LF>` then one line per item: `severity<TAB>line<TAB>column<TAB>endLine<TAB>endColumn<TAB>id<TAB>message`. Severity 1 information, 2 warning, 3 error; lines and columns are zero-based. The version grows with every compile. |
| `ListScripts()` | File names of `scripts\*.cs`, one per line, sorted. |
| `ReadScript(name)` | The text, empty when the file is missing. |
| `WriteScript(name, text)` | `saved`. A missing `.cs` extension is added; directories in `name` are dropped. |
| `DeleteScript(name)` | `deleted` or `not found`. |
| `Complete(source, offset)` | The request number as a string (`not started` before `Start`). `offset` is the position in UTF-16 units. Newer requests replace older ones. |
| `McpConfig()` | `enabled<TAB>port<TAB>token` of the MCP server (reads `mcp.cfg` and `token\Bearer.token`). |
| `McpTools()` | The `tools` array of `tools/list` as JSON. |
| `McpBegin(callParametersJson)` | Starts a tool call (`{"name":..,"arguments":{..}}`), returns a ticket number or `error:<reason>`. |
| `McpPoll(ticket)` | Empty while the call runs, then the `tools/call` result JSON; `error:<reason>` for an unknown ticket. |
| `McpCancel(ticket)` | Cancels a running call. |
| `CompletionResult()` | `request<TAB>prefixStart<TAB>prefixLength<LF>` then one line per item: `kind<TAB>name<TAB>detail`. `kind`: 0 keyword, 1 namespace, 2 type, 3 method, 4 property, 5 field, 6 variable, 7 other. Up to 300 items, best match first. A caller waits until `request` is at least the number `Complete` returned. |

### How completion decides

The prefix is the identifier before the cursor. After a `.` (also `?.`, and in qualified names) the receiver's type or namespace
is resolved and its members listed (instance members of a value, static members and nested types of a type, namespaces and
types of a namespace). Otherwise every symbol visible at the cursor is listed, plus the C# keywords. Names match when they start
with the prefix (exact case first, then ignoring case) or contain it. Methods are grouped by name, the detail shows the first
signature and `(+N overloads)`. Inside a comment or a string literal there is nothing to suggest.

## 3. The IDE

Opened from the Executor tab. It draws on the Direct3D layer (the window title carries the `[DX]` marker), so the Canvas budget does not apply.

| Key | Action |
|---|---|
| F5 | Compile and run the active document. |
| F6 | Compile only (diagnostics). |
| Ctrl+S / Ctrl+N | Save / new script. |
| Ctrl+Space | Completion list; it also opens while typing and after `.`. |
| Tab / Enter | Insert the selected completion. |
| Ctrl+wheel over the editor | Zoom 50..300 percent. |
| Ctrl+Backspace / Ctrl+Delete | Delete the previous / next word. |
| Ctrl+Left / Ctrl+Right (+Shift) | Move / select by word. |
| Shift+Delete / Ctrl+Insert / Shift+Insert | Cut / copy / paste (also Ctrl+X, Ctrl+C, Ctrl+V). |

Live check compiles the active document 0.8 s after the last edit and shows squiggles, gutter marks and the Error List.

## 4. Diagnostics for a mapper

`Lepidoptera_ExecutorWords[16]` (exported, plain 32-bit words, safe to read from Lua): 0 runtime state (0 stopped, 1 ready, 2 failed),
1 start failure stage (0 none, 1 payload directory missing, 2 coreclr module not found, 3 no longer given, 4 export missing, 5 thread attach
failed, 6 image open failed, 7 assembly load failed, 8 class not found, 9 method not found, 10 managed start failed), 2 core image bytes,
3 submit count, 4 polls that returned output, 5 last submit accepted (1/0), 6 tick count. `executor.log` in the payload folder records
every compile (`compiled in N ms, succeeded=...`), every run, assembly resolves and failures.

## 5. Constraints worth knowing

- A framework DLL can be mapped once per game start; reloading it in the same process hangs or crashes the game.
- `Executor.Core.dll` and `Executor.Compiler.dll` stay in the game's Mono for the session: changing them needs a restart. Files added to
  the payload apply live; Mono remembers a failed assembly resolve for the session.
- Game assemblies change with every patch, so game types are read from the live runtime's reflection (`GameIndex`), never from files.
- `GameIndex` lists the types of every non-system assembly once, on a low priority thread right after the runtime starts (about 80 thousand
  types in 4 s in Wuthering Waves); it only reads metadata and never stops or locks the game's assemblies. A file `no_game_index` in the payload
  folder switches it off.

### Language service (IntelliSense)

The editor asks a language service that runs on the semantic model of Roslyn over the script and its references (no workspace layer, no MEF): **completion** as you type, **parameter help**
for the call the caret is in (the overloads, the active parameter highlighted, `Ctrl+Up/Down` switches overload, `Esc` hides it), **hover** over a name for what it is and where it lives, and **F12** for its
definition: a place in the script is jumped to, a type of the game is decompiled from memory and opened in a read-only tab with the caret on the member, the framework is only named. The same answers are
available to agents through the `language` MCP tool.

By default the game's types are known by name only (the completion list is filled from the live runtime, calls stay dynamic). A script that starts with a comment

    // references: game

(or `// references: Aki.Game, UnrealEngine`) is compiled and understood against the real assemblies of the game: their metadata is copied once from memory (the game has no files), so completion, signature help
and hover know every type and member, and the script can be written without reflection. A game type with the name of an executor helper (`Player`, `Input`, `World`, `Vec3`) makes that name ambiguous in such a script:
qualify it (`Executor.Player`). Needs a scan of the process memory on first use (about 10 s).

### Scripts of several files

A script name may be a path (`lib/helpers.cs`). Two ways make several files one build (classes in any file, the top-level statements in the entry one):

    // include: lib/helpers.cs, other.cs      (paths relative to the script; included files may include others)

or a folder with a `project.exec` manifest (`key = value` lines, `//` comments):

    entry = main.cs            // the file with the top-level statements (default main.cs)
    exclude = old/*.cs, *.test.cs
    config = Debug             // a build configuration
    references = game          // like // references: game

Running (or compiling) any file of such a folder builds the whole project and starts its entry; the open text of a tab is used instead of the saved file. Diagnostics, exception frames and the language
service name the file they belong to.
