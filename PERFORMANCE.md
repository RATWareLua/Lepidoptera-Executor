# Making a script cheap: a guide

What was learned making `scripts/fpv_drun.cs` (the FPV drone: physics, an engine trace per step, ESP boxes on every monster, a blast with damage requests) cheap, with the numbers
measured in the game, so that the next script starts where this one ended. Every number below is a measurement in Wuthering Waves (the game's own runtime, Mono 9.0.6, x64, 8 cores) unless
it says *estimate*. Costs differ between machines and scenes; compare numbers taken in the same place, never across scenes.

The result for the drone, per frame while it flies (the game's own frame is 20-25 ms):

| | before | after |
| --- | --- | --- |
| the drone as a whole (`Fly`) | 553 us with 2 monsters (about 1.6 ms with 19, *estimate* from the per-monster costs) | 260-340 us with 11-14 monsters |
| ESP, per monster per frame | ~38 us | ~1 us |
| touch test, per monster per frame | ~30 us | ~2 us |
| one engine trace (both channels) in free air, same place | 164 us | 27-38 us |
| pinning the character (velocity, place) | 57-82 us | 5-6 us |
| first blast of a run | 360 ms (one frame) | 14 ms |
| first frame of a run, worst single frame | 314 ms | 66-114 ms (one load among other busy scripts: 352 ms, cause not found) |

## 1. Rules of thumb

1. **Measure before changing anything.** The first guesses about this script were wrong more than once (the pin was blamed on the character being pushed, a "large struct copy" on the camera
   settings was blamed, and neither was true). Put timers round the parts of a frame (section 3) and read the table.
2. **Per-frame cost is almost never arithmetic.** The physics of the whole drone is 14 us a frame. The cost is in calls into the game made by name (reflection, `dynamic`, `Activator`), in the engine
   itself, and in work done again that could have been kept.
3. **A cost that happens once is a hitch, not a load.** A frame that takes 300 ms is seen; 300 us a frame is not. Hunt the first-call costs (section 4.8) separately from the steady ones.
4. **Do not move to native code for this.** See 4.10: the arithmetic is already within a few times of native, and every call into the game goes through managed wrappers anyway.

## 2. What things cost in this runtime

Measured with `run_code` on the game thread, warmed up, one million repetitions for the small ones.

| Operation | Cost |
| --- | --- |
| a call through a delegate that is already compiled | 2.5-7 ns |
| a compiled getter (`Expression.Lambda(...).Compile()`) of a member | 9-50 ns |
| `dynamic` call, **site already bound** | 35 ns |
| `dynamic` call, **first time for that site** | **8 to 330 ms** (47, 54, 331, 8, 133 in one test), paid again in every run of the script |
| `MethodInfo.Invoke`, two float arguments, arguments array reused | 390 ns |
| `MethodInfo.Invoke` of a method with `out` parameters | ~1 us |
| `ConstructorInfo.Invoke` (constructor already found) | 240 ns |
| `Activator.CreateInstance(type, three floats)` | **3 us** |
| `Type.GetMethod("Name")`, every call | 1.4 us |
| `Type.GetProperty("Name")` on a type with 838 properties (the camera post-process settings) | **30 us** |
| `FieldInfo.GetValue` (boxes a float) | 1.4 us |
| the helpers of the executor: `Player.Position` get / `Player.Velocity` get / `Player.Velocity` set / `Player.IsAvailable` / `Input.IsDown` | 3.4-15 us / 3.3 us / 11.5 us (57-82 us in flight) / 0.6 us / 0.4 us |
| `Cast<object>().FirstOrDefault(type.IsInstanceOfType)` over 13 components | **4.7 us**; the same by a plain `foreach` 1.3 us |
| a call into native code through `delegate* unmanaged` (a harmless export of `kernel32`) | 22 ns (a managed delegate is 2.5 ns) |
| `Expression.Compile` of a small lambda | 0.27 ms warm, 7-21 ms the first time (the compiler itself is cold) |
| `System.Numerics.Vector3`: add, `Dot`, `Length` | **183 ns**; the same with scalar floats 41 ns |
| `SegmentDistance` (closest points of two segments), `Vector3` / scalar floats | **621 ns / 74 ns** |
| `MathF.Sqrt` / `MathF.Sin + Cos` | 17 ns / 78 ns (calls, not instructions) |
| `Draw.FillRect` / `Draw.Line` / outlined `Draw.Text`, the managed side only | 0.15 us / 0.7 us / 0.3 us |

Facts about the runtime that follow from this:

- The game's `coreclr.dll` is Mono 9.0.6 (the README says so; `RuntimeInformation` reports ".NET 9.0.6" and the Mono types are present). Its JIT does not turn `System.Numerics.Vector3` into vector
  instructions: `Vector128.IsHardwareAccelerated` is true, `Vector256` is not, and `Vector3` code is 4.5 to 8 times slower than the same code on scalars.
- Lookup by name is the hidden cost: every `GetMethod`, `GetProperty`, `GetField`, `Activator.CreateInstance(type, args)` pays for finding the member, and the time grows with the number of members
  of the type.
- `dynamic` is cheap after the first call of a site and ruinous at the first. Every `dynamic` expression in the text is a site of its own.

## 3. How to measure

### 3.1 A micro-benchmark

Run it with `run_code` (inline source). Touch game objects inside `OnGameThread`. Warm up first (the first calls include JIT), then time many repetitions, and **check that the fast version returns
the same as the slow one** (the first version of the compiled trace in this work returned plausible nothing because of a null object, and looked ten times faster).

```csharp
double Time(string name, int n, Func<int, long> body)
{
    long sink = 0;
    for (int i = 0; i < 5000; i++) sink += body(i);             // warm up: the JIT and the caches
    var sw = Stopwatch.StartNew();
    for (int i = 0; i < n; i++) sink += body(i);
    sw.Stop();
    Print(name.PadRight(44) + (sw.Elapsed.TotalMilliseconds * 1e6 / n).ToString("F1").PadLeft(10) + " ns/op");   // use the sink somewhere so nothing is optimised away
    return sw.Elapsed.TotalMilliseconds * 1e6 / n;
}
```

Compare the two versions **at the same place in the game, in the same run**. The compiled trace measured 9 us against 43.5 us in free air at one spot, 27-38 us against 164 us on a ring of rays
round the player, and 66-126 us per step in flight (where the engine's own work next to buildings dominates): all true, none comparable with another.

### 3.2 A profiler for a frame callback

Put a timer round each part of the frame, report every N flying frames (count frames, not seconds: scripts have no timers of their own) and when the callback is switched off, to the Output and to a
file. Parts include the parts they call; say so in the names. The pattern that worked, in about 40 lines:

```csharp
const int PFly = 0, PSweep = 1, PCount = 2;                      // one id per part
string[] profNames = { "Fly (whole frame)", "Sweep" };
long[] profTicks = new long[PCount], profMax = new long[PCount];
int[] profCalls = new int[PCount];
int profFrames = 0;
long ProfBegin() => System.Diagnostics.Stopwatch.GetTimestamp();
void ProfEnd(int id, long start)
{
    long ticks = System.Diagnostics.Stopwatch.GetTimestamp() - start;
    profTicks[id] += ticks; profCalls[id]++;
    if (ticks > profMax[id]) profMax[id] = ticks;                 // the maximum shows the hitches the average hides
}
void ProfReport(string why)
{
    double us = 1e6 / System.Diagnostics.Stopwatch.Frequency, ms = 1e3 / System.Diagnostics.Stopwatch.Frequency;
    var lines = new List<string> { "prof (" + why + "): " + profFrames + " frames", "  part".PadRight(38) + "calls".PadLeft(7) + "avg us/call".PadLeft(13) + "max ms".PadLeft(9) + "us/frame".PadLeft(10) };
    for (int i = 0; i < PCount; i++)
        if (profCalls[i] > 0) lines.Add(("  " + profNames[i]).PadRight(38) + profCalls[i].ToString().PadLeft(7) + (profTicks[i] * us / profCalls[i]).ToString("F1").PadLeft(13)
            + (profMax[i] * ms).ToString("F2").PadLeft(9) + (profTicks[i] * us / Math.Max(1, profFrames)).ToString("F1").PadLeft(10));
    foreach (var line in lines) Print(line);
    File.AppendAllLines(Path.Combine(PayloadDirectory, "prof.txt"), lines.Append(""));
    Array.Clear(profTicks); Array.Clear(profMax); Array.Clear(profCalls); profFrames = 0;
}
```

To time a function without touching its body, rename it and put a wrapper under the old name (the callers do not change):

```csharp
bool Sweep(Vector3 from, Vector3 to, out Vector3 stop, out Vector3 normal)
{
    long t = ProfBegin();
    bool result = SweepCore(from, to, out stop, out normal);
    ProfEnd(PSweep, t);
    return result;
}
bool SweepCore(Vector3 from, Vector3 to, out Vector3 stop, out Vector3 normal) { ... the old body ... }
```

Do it on a copy of the script (the profiler copy of the drone is made from the real script by a patch, so the two never drift apart: apply the patch again after every change). Read the report like this:

- **us/frame** says what a part costs the frame on average; **avg us/call** what one call costs; **max** shows the hitches. A part that is called on some frames only (the blackout after a blast)
  has a small us/frame and a large us/call: report both.
- **Sum the parts and compare with the whole.** The first reports of the drone showed 770 us for the frame and 170 us in the parts; the rest was the interface of the game being asked by name every
  frame and the character being pinned through helpers. Markers inside the big function (input, forces, world, camera) closed the gap to 10 us.
- **Separate the reports by scene.** Free flight, flight among monsters, the blast frames: mixed together they hide each other.
- Add a counter before believing a story about why something is slow. "The character is pushed back every frame" was a story; the counter said 0.

## 4. Techniques

### 4.1 Compile the call once instead of looking it up every time

A property read, a method call or a field store through reflection is looked up by name, boxed and invoked, 1-5 us (30 us on a type with many members). The same operation as a compiled delegate is
10-50 ns. Make the delegate once per type, keep it in a dictionary, call it.

```csharp
Func<object, T> CompileMember<T>(Type owner, MemberInfo member)
{
    var o = Expression.Parameter(typeof(object));
    return Expression.Lambda<Func<object, T>>(Expression.Convert(Expression.MakeMemberAccess(Expression.Convert(o, owner), member), typeof(T)), o).Compile();
}
Func<object, T> CompileGetter<T>(Type owner, string member) =>
    CompileMember<T>(owner, (MemberInfo?)owner.GetProperty(member, AnyMember) ?? owner.GetField(member, AnyMember) ?? throw new MissingMemberException(owner.Name, member));
Func<object, T> CompileCall<T>(Type owner, string method)               // a method without arguments
{
    var o = Expression.Parameter(typeof(object));
    return Expression.Lambda<Func<object, T>>(Expression.Convert(Expression.Call(Expression.Convert(o, owner), owner.GetMethod(method, Type.EmptyTypes)!), typeof(T)), o).Compile();
}
```

- `Expression.MakeMemberAccess` with a `MemberInfo` reaches non-public members too; `Expression.Property(expr, "Name")` does not.
- The game's types are not known to the compiler of the script (they are reached by `FindType`), so the lambda takes `object` and converts inside the expression.
- Several values out of one object: a struct of your own, filled by `Expression.MemberInit`, not a tuple or out parameters. The structs are declared after the statements of the script.

```csharp
struct CapsuleData { public float X, Y, Z, Radius, HalfHeight; }
var capsule = typeof(CapsuleData);
readCapsule = Expression.Lambda<Func<object, CapsuleData>>(Expression.Block(capsule, new[] { actor, location },
    Expression.Assign(actor, Expression.Convert(component, actorComponentType)), Expression.Assign(location, Expression.Property(actor, locationProperty)),
    Expression.MemberInit(Expression.New(capsule), Expression.Bind(capsule.GetField("X")!, Axis("X")), ... )), component).Compile();
```

Measured: the place of an entity (3 reads by name + boxing) 3.8 us, compiled 50 ns; the damage table (11 224 rows, seven fields each) 215 ms, compiled getters 10.7 ms, with equal checksums;
the velocity of the character 11.5 us through the helper (57-82 us in flight), the compiled setter 0 us.

**Always compare the compiled version with the reflection one on the real data** (all rows, a hundred entities) before trusting it. A compiled getter that fails does so loudly (an exception from
`Compile` or at the first call), one that is wrong does not.

### 4.2 Compile a call into the engine: values in, a struct out

`UKismetSystemLibrary.SphereTraceSingle` has thirteen parameters, two of them by reference, and used to be called through `MethodInfo.Invoke` with boxed arguments, two `Activator` vectors and
`dynamic` reads of the result (164 us in free air at one spot). Compiled once per trace channel it is 27-38 us there. What the work took:

```csharp
// parameters that are by reference get a local of their own, set before the call
Expression ByRefArgument(ParameterInfo parameter, Expression value, List<ParameterExpression> locals, List<Expression> steps)
{
    if (!parameter.ParameterType.IsByRef) return value;
    var local = Expression.Variable(parameter.ParameterType.GetElementType()!);
    locals.Add(local); steps.Add(Expression.Assign(local, value));
    return local;
}
// a game struct made of floats, by the constructor that takes that many numbers
Expression NewFloats(Type type, params Expression[] values) { ... first constructor whose parameters are all float or double, floats preferred ... }
```

- **Find out whether a game type is a class or a struct before you rely on `Default`.** `FHitResult` is a **class**: `Expression.Default(type)` is `null`, and passing it as the `ref` argument raised
  `NullReferenceException` inside the compiled call. The fix is what the script always did: one object kept between calls, in a holder (`StrongBox<T>`), taken into a local before the call and
  stored back after it (the callee may replace the reference).
- Enum arguments are constants: `Expression.Constant(Enum.ToObject(type, value), type)`, one delegate per value (one per trace channel).
- Read the fields of the result only when the call says there was a hit. A result that is not a hit holds nothing to read.
- Return a small struct (`TraceHit { Hit, X, Y, Z, NX, NY, NZ }`), not an object.
- Do not take the world from a parameter: `Expression.Property(null, worldProperty)` reads the static property inside the expression.

How much this saves in flight depends on how much the engine itself does: 164 against 27-38 us at one spot, but 31-60 us per step in flight (next to geometry) because the trace itself is most of it.
Fewer traces beat faster calls: the second channel is swept only as far as the hit of the first (nothing farther can be nearer), with the same result.

### 4.3 Do not leave `dynamic` in code that runs once

A `dynamic` site binds when it first runs, and in this runtime that costs **8 to 330 ms per site**, again in every run of the script. The drone had about 25 sites: the entering of a flight cost
128 ms, the first blast 93 ms, the first frame of a script 43 ms for one `GetEntityNoBlueprint`. `RuntimeHelpers.PrepareMethod` does not help, the binding happens at run time.

Replace them with a method looked up once and invoked, or a compiled getter:

```csharp
var invokeMethods = new Dictionary<(Type, string), MethodInfo>();
object? Invoke(object target, string name, params object?[] arguments)
{
    var key = (target.GetType(), name);
    if (!invokeMethods.TryGetValue(key, out var method))
        invokeMethods[key] = method = key.Item1.GetMethod(name, BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance | BindingFlags.Static | BindingFlags.FlattenHierarchy)
            ?? throw new MissingMethodException(key.Item1.Name, name);
    return method.Invoke(target, arguments);
}
```

- `Invoke(controller, "SetViewTargetWithBlend", spawned, 0f, Blend(), 0f, false, false)`: with reflection every parameter must be given, optional ones too (the `dynamic` call filled them in). Check the
  signature first: `GetMethod(name).GetParameters()`.
- A `dynamic` call on a site that is already bound is cheap (35 ns). Leaving it in a loop that has run a thousand times is no problem; leaving it in the first frame of a flight is.
- After this the first blast of a run cost 14 ms instead of 93, entering a flight 71 ms for the first time and 2.6-8.5 ms after, the first blast reply handling 9 ms instead of 27.

### 4.4 Do not look up what you can keep

A list of what was found by name every frame and what was done about it:

| Found every frame | Cost | Done |
| --- | --- | --- |
| `GetProperty("NativePtr")` in a pointer compare | 1.4+ us twice a frame | a compiled getter per type (`Ptr`) |
| the roots of the game's interface (three `GetProperty` calls on a big type per root, every frame while the interface is hidden) | not measured alone; part of the ~190 us the markers closed | the `PropertyInfo`s in a dictionary |
| `GetProperty(name)` for each of two post-process settings (838 properties) | ~30 us each, 63 us an update | the `PropertyInfo` per name, kept |
| `Player.Velocity = zero` and `Player.Position` through the helpers | 57-82 us in flight | a compiled setter and place reader, the movement component found once per character |
| the entity of the player, found by `dynamic` | 54 ms the first time | a compiled call per type |

When something is read every frame through a helper of the executor (`Player.*`, `Input.*`), time it in isolation. The helpers look members up by name each call, which is fine once a second and not
fine a hundred times a frame.

### 4.5 Keep what does not change, read what does

The monsters near the drone were classified every few frames, from scratch, for every entity: eight component searches and three method lookups, ~45 us each (a hundred entities: a visible hitch).
Now:

- The components of an entity are found **once** and kept in an object (`MonsterInfo`: entity, its creature data, actor, death and attribute components, its id, how to ask whether it is still valid).
- Every frame only what changes is read, through compiled delegates: *is it still valid and alive* and *where is it* (the capsule), ~0.1 us.
- A cache entry is checked cheaply before it is trusted: the creature id still equals the one it was made for. An entity that had **no** such components is remembered too, with its component
  count, and looked at again only when the count changes (components can come after the entity).
- The cache is rebuilt from each answer of the game, so entities that left are dropped.
- **One query serves every use** (touch test, ESP, blast): one radius, one refresh every six frames (the blast asks again at once). Two lists asked separately cost twice and disagreed.
- What is the same for everyone in a frame is computed once a frame: the shift between the space of the entities and the space of the camera (`Shift()`, remembered by frame number).

Measured with 14-22 monsters: ESP and touch test cost ~3 us per monster per frame together (before: ~70 us).

### 4.6 Cheap rejection before the expensive test

- The touch test samples the way of the drone against every monster capsule. A **box test** first: the box of the whole way of this frame against the box of the capsule grown by the touch distance
  (six comparisons on scalars). A monster whose box is clear is not sampled, and it costs nothing more.
- Trace channels: the second only as far as the first hit (4.2).
- The order of conditions: the cheap test first, the call into the game last.

### 4.7 Allocations and strings

The text of a distance box ("37 m") is made again every frame for every monster; the strings 0..100 are made once (`MeterText`). It is the least valuable item here: the measured cost of the
whole drawing code is small (below), and the allocator is not the bottleneck. Do it when it is free.

### 4.8 First-call costs: warm up, and spread the warm-up

Everything that is slow the first time is a hitch at the worst moment. The drone's first blast cost 360 ms; its entering a flight, its first monster query, its first trace each had a share. What
worked, in order of how much it gave:

1. **Remove `dynamic`** (4.3). It was the largest part.
2. **Do the first call early**, when nobody is looking: a `WarmUp` on the first frame that the character exists reads the damage table, compiles the engine calls, runs one trace that really hits
   something (so that the reading of a hit is done once) and asks for the monsters once.
3. **Compile the methods of the script on the script's own thread**, at its start: `RuntimeHelpers.PrepareMethod(method.MethodHandle)` for every method of every type of the script's assembly. It
   works in this runtime (16 methods of a small test script took 0.3 ms). It does not warm generic code of the base library or `dynamic` sites.
4. **One step of the warm-up per frame**, not all of it in one: the steps together took 314 ms in one frame, a stop everybody sees; as steps of 19-110 ms the worst frame was 66-114 ms in four of five loads. Steps of one warm-up vary a lot from load to load when other scripts are busy (the same step took 77 ms once and 352 ms
   another time; no garbage collection happened in the loads that were instrumented, so that is not the cause, and what is was not found).
   The state is a counter and a `switch`; the script works with whatever has not been warmed yet, it only pays when it first needs it.
5. **A fetch from the game that is slow is its own step**: the damage table (11 224 rows) takes the game itself 31-75 ms to hand over, and sorting it into pools after is another step.

Observed and not explained: the very first run of a script of a given name in a game session costs one frame of 314-421 ms; the same script run again costs 66-80 ms. Do not read a single
first-run number as the cost of the script.

Things tried that did not help: `Array.Sort` on integer keys instead of a comparer through a dictionary was slower (65 ms against 25: the generic code was cold), and a comparison of
`Sort` variants taken once is not worth anything; measure the whole step, warm and cold.

### 4.9 Arithmetic on this runtime

- Write hot math on **scalar floats**. `Vector3` is not vectorised here: `SegmentDistance` 621 ns on `Vector3`, 74 ns on scalars.
- `MathF.Sqrt` is a call (17 ns), `MathF.Sin + Cos` 78 ns. Count them in a hot loop.
- The drone's own physics is 14 us a frame, so it was **not** rewritten (the attitude and forces use `Vector3`). A function that runs for every monster against every fragment of a blast is the place
  to do it: the blast ran ~1200 segment tests, ~90 us in total at the scalar cost against ~750 us on `Vector3` (*estimate* from the per-call numbers).

### 4.10 Native code (C, FASM, TCC) is not the answer

Asked as a question about adding a second scripting language: no.

- The step into native code costs 22 ns against 2.5 ns for a managed delegate; scalar C# is 74 ns for `SegmentDistance`, and native C would be 10-15 ns (*estimate*, nothing was built). The gain would be
  a few times on something that costs microseconds a frame.
- The costs that matter are calls into the game, which go through managed wrappers whatever the language of the caller is, and the engine's own work.
- A second compiler in the game process brings executable memory, loading that no safety net covers (a crash has no stack), and a toolchain in the IDE to maintain.

### 4.11 Drawing

The managed side of a draw command is cheap: `FillRect` 0.15 us, `Line` 0.7 us, an outlined `Text` 0.3 us, a thousand rectangles of noise with their random numbers ~0.5 ms. In the drone the HUD,
the ESP boxes and the video noise together are ~70 us a frame in flight; the blackout after a blast (1 500 rectangles) is 320-640 us per frame for 1.8 s. This was **not** optimised: the
ways, if it ever matters, are one noise texture (`Texture.FromRgba`) drawn with a random window (`Draw.Image` takes `u0, v0, u1, v1`) instead of a thousand rectangles, and `Draw.Polyline` for
the skull (230 paths of about six points, now one `Line` and one `FillCircle` per point). The GPU side was not measured.

## 5. A checklist for a new script

1. Write it plainly first. Make it work.
2. Put the profiler (3.2) on a copy. Fly or play the scene that matters, in the two or three situations it will be used in. Read **us/frame** and **max**.
3. For each part above ~5% of the frame, in order: find out what it calls by name (reflection, `Activator`, `dynamic`, `GetMethod`, a helper of the executor that does), and replace it with a
   compiled delegate (4.1, 4.2) or a kept lookup (4.4). Verify the fast version against the slow one on real data.
4. Keep what does not change (4.5), reject early (4.6), share one query (4.5).
5. Search the script for `dynamic` and for first-use work (a table fetch, a compile, a first query), and move them to a staged warm-up (4.3, 4.8).
6. Measure again in the same scenes. Compare **per unit** (per monster, per step) when the scene differs.
7. Stop when the rest is a few percent of a frame. The drone costs 260-340 us of a 22 ms frame (~1.3%); the remaining parts (HUD 70 us, engine traces 50 us, input 28 us) are not worth more work.

## 6. What is not known

- A script started with `// references: game` is compiled against the real types of the game (docs/API.md), which would remove the reflection layer altogether (typed calls, typed structs, no
  `dynamic`). It was not tried in the game for this work; the drone still reaches the game by name.
- The cost of the trace in flight splits into the engine's part and ours only roughly (164 us before and 27-38 us after in free air at one spot; 31-60 us in flight).
- The one-frame cost of the first run of a script name (4.8) was not explained.
- The helpers of the executor (`Player.*`, `Input.*`, `GameBindings`) still look members up by name; making them compiled would benefit every script. It is not done: it needs a new build of the
  executor and a restart of the game.
