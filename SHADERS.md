# Shaders

A script can draw things of the game with a pixel shader of its own: metal, glass, an outline that breathes, one colour for what you see and another for what is behind a wall. This is the guide, from the
first shader to the whole of it. The members are listed in [API.md](API.md#shaders-of-your-own-shaders).

It works in games on Direct3D 12 with shader model 6 (Wuthering Waves is one). Everything runs from a script; nothing of it needs another DLL.

1. [How it works](#how-it-works)
2. [The first shader](#the-first-shader)
3. [Compiling](#compiling)
4. [What the shader gets](#what-the-shader-gets)
5. [Finding a shader of the game](#finding-a-shader-of-the-game)
6. [How it is drawn: the pass](#how-it-is-drawn-the-pass)
7. [What is hidden: layers](#what-is-hidden-layers)
8. [Copies of a mesh](#copies-of-a-mesh)
9. [Changing it while the game runs](#changing-it-while-the-game-runs)
10. [When it does not look right](#when-it-does-not-look-right)
11. [After an update of the game, and the limits](#after-an-update-of-the-game-and-the-limits)
12. [The whole example](#the-whole-example)

## How it works

The game draws with *pipelines*: a vertex shader, a pixel shader and the states around them (depth test, blending, culling). `Shaders.Patch` names a pixel shader of the game by its **digest**, 32
hexadecimal digits that stand for exactly this shader. From then on, whatever the game draws with it is drawn with yours: at the same place of the frame, with the same mesh, the same buffers and
textures. The game's own pipeline is not touched; when the patch goes, the game draws as before.

So there are always three things:

* a **material of the game** whose place in the frame you take,
* the **digest** of its pixel shader,
* **your shader**, which has to fit the vertex shader of that material.

Everything the game draws with that shader changes. That is why one takes a material nothing on the screen uses, and gives it to a copy of the mesh.

## The first shader

[The whole example](#the-whole-example) at the end of this page puts a coat of light over your character. In short:

```csharp
ShaderBuild build = await Shaders.Compile(hlsl);                       // 1. the text becomes a shader
if (!build.Succeeded) { Print(build.Errors); return; }                 //    text.hlsl(12,5): error: use of undeclared identifier 'colr'

ShaderPatch patch = Shaders.Patch(digest, build.Code,                  // 2. in the place of the game's, before the game draws with it for the first time
    new ShaderPass { Blend = ShaderBlend.Over, DepthTest = ShaderDepth.GreaterEqual });

// 3. a copy of the mesh with that material (on the game thread, see "Copies of a mesh")

Print(patch.State);                                                    // ShaderPatchState { Pipelines = 1, Patched = 1, Failed = 0, Error = 0, Uses = 812 }
```

`Patched` is the number of pipelines that have your shader, `Uses` how often the game has chosen one of them. When both are above 0, your shader is on the screen. The patch goes with the script; undo
what you did to objects of the game yourself, with `OnUnload`.

## Compiling

```csharp
ShaderBuild build = await Shaders.CompileFile(@"C:\shaders\metal.hlsl", new ShaderBuildOptions
{
    Defines = new[] { "STEPS=4", "SOFT" },
    IncludeFolders = new[] { @"C:\shaders\kit" },
});
```

* The compiler is Microsoft's DXC, and it is a download of its own: unpack `LepidopteraExecutor-modding.zip` of the release into `Documents\Lepidoptera Executor`. Players of your mod do not need it when you
  ship the compiled shader. `Shaders.CanCompile` says whether it is there. It runs as a process of its own with a low priority: the game goes on, and nothing of it is loaded into the game. A small shader takes about 50 ms, a big one a second.
* A text with an error is **no exception**: `Succeeded` is false, `Errors` is a readable text, and `Messages` has file, line and column of each error and warning.
* The result is kept in `shader_cache`. The same text with the same includes, defines and compiler is not compiled again, also after a restart of the game. `UseCache = false` leaves it out.
* `Compile` takes a text, `CompileFile` a file. An `#include` looks beside the file that asks, then in `IncludeFolders`.
* A shader compiled elsewhere works too: `dxc -T ps_6_0 -E main -Fo own.dxil own.hlsl`, then `File.ReadAllBytes`. The output of the older `fxc` is refused: Direct3D 12 does not mix the two kinds.

## What the shader gets

Your shader takes the seat of the game's, so it gets what sat there:

* **Inputs**: what the vertex shader of the game writes. The names and the order have to match; an input the vertex shader does not write makes the device refuse the pipeline (`State.Failed`).
* **Buffers and textures**: at the registers the game binds for the material.

For the three translucent materials below this is the head to begin with (game 4.0.13):

```hlsl
cbuffer View : register(b0) { float4 view[376]; };        // the camera and the frame
cbuffer Primitive : register(b2) { float4 body[45]; };    // the mesh that is drawn
struct Input {
  float4 along : TEXCOORD10_centroid;                     // the tangent
  float4 normal : TEXCOORD11_centroid;                    // the normal, in the world
  float2 picture[4] : TEXCOORD0;                          // [2] for the materials with _CM
  float4 fog : TEXCOORD7;
  float4 pixel : SV_Position;                             // x, y in pixels; z the depth, near is 1 and far is 0; w the distance in cm
  bool front : SV_IsFrontFace;
};
```

| Material (`/Game/Aki/Render/Shaders/Effect/EffectMaterial/...`) | Digest | |
|---|---|---|
| `SkeletalMesh/M_SimpleEffect_SK.M_SimpleEffect_SK` | `01AEEE6710F82327B00DCFB8253A0FD2` | `picture[4]`; samples its parameter `Base` at `t1` |
| `CharacterMesh/M_SimpleEffect_CM.M_SimpleEffect_CM` | `1360D6D08596F021F586131A6C7A7FDC` | `picture[2]` |
| `CharacterMesh/M_AdvancedEffect_CM.M_AdvancedEffect_CM` | `30CD0F26B4F64CC47E0003192DE9430A` | `picture[2]` |

Rows of the buffers that are good to know:

| Row | What |
|---|---|
| `view[44]` to `view[47]` | From `SV_Position` to a place: `p = x * view[44] + y * view[45] + z * view[46] + view[47]`, then `p.xyz / p.w`. The camera is near the middle of that space. |
| `view[60].xyz` | Where the camera looks. |
| `view[68].xyz` | The camera in that space: `normalize(view[68].xyz - place)` is the direction to the eye. |
| `view[70].xyz` | What is added to a place of the world to get into that space. |
| `view[148].z` | Seconds, for things that move. |
| `body[0]` to `body[3]` | The transform of the mesh: its three directions, and in `body[3]` its place in the world. |
| `body[27]` to `body[33]` | **Your own numbers.** `SetCustomPrimitiveDataVector4(0, ...)` fills row 27, `(4, ...)` row 28, and so on. This is how every body gets a colour of its own with one shader. |

The colour is linear light, and the game goes on with it: anti-aliasing, bloom and tone mapping come after. A body made for a brightness of 1 is usually too bright; about half of that is a good start.

## Finding a shader of the game

The digest of a material is found by watching what the game makes for it:

```csharp
long before = Shaders.PipelineCount;
// ... now have the game draw something with the material for the first time ...
foreach (GamePipeline made in Shaders.Pipelines(before)) Print(made);
```

A line has the digests of the vertex and the pixel shader, how many images are drawn into, and the states. A material makes several pipelines: the depth passes have no pixel shader or no image, the one
you want draws into an image (a translucent one: `Blends`, and it does not write the depth).

Nothing in the list? The game makes the pipelines it knows from earlier sessions while it starts, before the executor is there. Give the material another render state, `bDisableDepthTest` or `TwoSided`
for example: the game makes a new pipeline for it. For the same reason **patch before the material is drawn for the first time**, and give the state back when the script goes.

## How it is drawn: the pass

`ShaderPass` holds the states. What is not set stays as the game has it.

| Member | |
|---|---|
| `DepthTest` | The depth of the game is reversed (near is 1): `GreaterEqual` is the usual test, `Always` draws through everything. |
| `DepthWrite` | Whether the depth is written. A translucent material writes none. |
| `Cull` | `Back`, `Front`, `None`. |
| `Blend` | `Over`: the shader gives its colour **already multiplied by the opacity**, and the opacity in `a`. `Add`: light on top. `Off`: the picture is replaced. |
| `Layer`, `Color`, `Image`, `Depth`, `ReadsLayer` | Where it draws and what it reads, see below. |

`patch.Update(code, pass)` changes the shader and the states at once; hand over the pass every time, or its states are the game's again.

## What is hidden: layers

With the depth test of the game a body stops at the wall; with `Always` it lies over everything, and its far arm shines through its chest. For a clean picture on both sides of a wall the body needs a
depth of its own and a memory of where the wall was. That is a **layer**: up to four images and a depth buffer of the script, as large as the picture and empty at the beginning of every frame.

Three copies of the mesh, drawn one after the other:

| | Material | Shader | Pass |
|---|---|---|---|
| 1. mark | `M_AdvancedEffect_CM` | writes 1 | tested against the depth **of the game**, colour into image 0 |
| 2. shape | `M_SimpleEffect_CM` | writes 1 | tested against and written into the depth **of the layer** |
| 3. coat | `M_SimpleEffect_SK` | your material | tested against the depth of the layer, colour onto the picture, reads image 0 |

```csharp
ShaderLayer layer = Shaders.CreateLayer(images: 2, ShaderFormat.R8, keyWidth: 61, keyHeight: 7);
Shaders.Patch(mark, markCode, new ShaderPass { Layer = layer, Color = ShaderTarget.Layer, Image = 0, DepthTest = ShaderDepth.GreaterEqual, DepthWrite = false });
Shaders.Patch(shape, shapeCode, new ShaderPass { Layer = layer, Color = ShaderTarget.Layer, Image = 1, Depth = ShaderTarget.Layer, DepthTest = ShaderDepth.GreaterEqual, DepthWrite = true });
Shaders.Patch(coat, coatCode, new ShaderPass { Layer = layer, Depth = ShaderTarget.Layer, DepthTest = ShaderDepth.GreaterEqual, DepthWrite = false, ReadsLayer = true, Blend = ShaderBlend.Over });
```

In the coat, the mark says pixel by pixel whether something stands before the body, be it a wall or a blade of grass:

```hlsl
Texture2DArray<float> layer : register(t1);
...
const bool open = layer.Load(int4(input.pixel.xy, 0, 0)) > 0.5f;    // x, y, image, mip
```

**How the layer gets to `t1`.** A shader can only read what the game binds. So the script makes a texture of the game with exactly the key size, one nothing else has, and gives it to the material; where the
game binds that texture, the shader finds the layer:

```csharp
int generation = layer.State.Generation;             // 0 until something was drawn into the layer
if (generation != 0 && generation != shown)          // and another number after a change of the resolution: make the texture again
{
    var key = UKismetRenderingLibrary.CreateRenderTarget2D(world, 61, 7, ETextureRenderTargetFormat.RTF_RGBA8, null, false);
    dynamicMaterial.SetTextureParameterValue(new FName("Base"), key);
    shown = generation;
}
```

**The order** of the three copies is that of `SetTranslucentSortPriority` (-300, -200, -100).

Two things that are easy to miss:

* The mark has to be drawn a few centimetres nearer than the body (`SV_Depth`), because the body of the game lies in its depth at the very same place, and the hull of its black outline a little before it:
  `depth = input.pixel.z * away / (away - 3 - 0.0025 * away)` with `away = input.pixel.w`.
* The coat has to be a trace nearer than the shape (`depth = input.pixel.z * 1.0005`): two vertex shaders do not round alike, and the body gets holes otherwise.

## Copies of a mesh

A copy is a `USkeletalMeshComponent` on the same actor that takes its pose from the original (`SetMasterPoseComponent`). What makes the difference between a clean one and a flickering one:

* **Level of detail.** `SetForcedLOD(1)` on the copy, and on the original as well when the two are compared pixel by pixel: with fewer details its surface lies elsewhere. Put the old value back
  (`GetForcedLOD`).
* **Doubles.** Meshes of characters hold parts that draw the same body again: the black outline (`_OL` in the name of the material), eyes that shine through hair (`_HETA`). Hide them in the copy with
  `ShowMaterialSection(slot, slot, false, 0)`.
* **Behind a wall** the game stops moving what nobody sees: `VisibilityBasedAnimTickOption = AlwaysTickPoseAndRefreshBones` on the original, and the old value back at the end.
* **Through a wall** the game does not even draw the copy, unless its material has `bDisableDepthTest`. The pass of the patch tests the depth all the same.
* No shadow (`SetCastShadow(false)`), no collision (`SetCollisionEnabled(NoCollision)`).
* A change of the outfit or of the world takes the mesh away: look now and then whether `SkeletalMesh` is still the one that was copied, and whether the objects are valid.

## Changing it while the game runs

```csharp
DateTime seen = default;
while (!IsStopRequested)
{
    DateTime now = File.GetLastWriteTimeUtc(path);
    if (now != seen)
    {
        seen = now;
        ShaderBuild build = await Shaders.CompileFile(path);
        if (build.Succeeded) patch.Update(build.Code, pass); else Print(build.Errors);
    }
    await Task.Delay(500);
}
```

Save the file and look at the game. An editor may still be writing when the script sees the change; `CompileFile` waits for that. The graphics driver translates a new shader on the game's thread: a small one is not felt, one with a dozen materials stops the picture for up to a second.

A few habits that pay:

* **Fix the light to the line from the camera to the body**, not to the screen, or it runs over the body with every turn of the camera.
* **Fix patterns to the body** (`dot(place - body[3], body[0])` and so on, divided by its size), and let them fade out where they get finer than a few pixels: `fwidth` says how fine. Otherwise they flicker.
* A body in high grass is cut up by every blade. That is right, but a loud pair of colours makes it restless.

## When it does not look right

| | |
|---|---|
| Nothing changes, `Pipelines = 0` | The game has not made a pipeline with this digest since the patch: the material is not drawn, it was drawn before the patch (change a render state), or the digest is of another version of the game. |
| `Failed > 0`, `Error = 0x80070057` | The device refused your shader: an input the vertex shader does not write, or a buffer or a texture the game does not bind there. The game's own shader is drawn. |
| "these bytes are not a signed shader container" | Output of `fxc`, or a file cut short. |
| "The shader ... is patched by the script ..." | One script at a time can have a digest. |
| It flickers between two shapes | The level of detail, see [Copies of a mesh](#copies-of-a-mesh). |
| Black, or colours that jump | A division by zero or a power of a negative number. `max(x, 0)` before `pow`, `max(length, 0.001)` before a division. |
| Much too bright | The colour is not multiplied by the opacity (`Blend.Over`), or it is not linear: `pow(srgb, 2.2)`. |
| The layer reads as empty | The key texture is missing or was made before `Generation` changed, or another texture has its size. |

## After an update of the game, and the limits

A digest belongs to one version of a shader. When an update changes the material, `Pipelines` stays 0 and nothing is drawn wrongly: look the digest up again, and check the head of the shader if the device
refuses it.

Often only the pixel shader is another one. Then the new digest stands beside the old vertex shader, and what your shader gets has not changed:

```csharp
const string Vertex = "4DCFEB8B20D4BE7C01DFA65E87FD679A";   // GamePipeline.VertexShader of the material, noted when it still worked
for (var part = Shaders.Pipelines(); part.Count > 0; part = Shaders.Pipelines(part[^1].Number))
    foreach (GamePipeline made in part)
        if (made.VertexShader == Vertex && made.IsBlended) Print(made.PixelShader);
```

* Pixel shaders of Direct3D 12 only; no vertex, compute or mesh shaders.
* 32 patches at once in the process, 4 layers, 4 images in a layer.
* A shader cannot ask for a buffer or a texture that the game does not bind for the material. The only door is a texture parameter of the material, and the layer comes in through it.
* A patch changes what is drawn on this computer, nothing else.

## The whole example

Save it as `scripts\shader_example.cs`. The material and the digest are those of Wuthering Waves 4.0.13.

```csharp
// references: game
// A shader of your own on your character: the shortest complete way, explained above. Unload the script to take it off again.
// The chams of LepidopteraHub use the same material of the game: switch them off first.
using UnrealEngine;

const string Material = "/Game/Aki/Render/Shaders/Effect/EffectMaterial/SkeletalMesh/M_SimpleEffect_SK.M_SimpleEffect_SK";
const string Digest = "01AEEE6710F82327B00DCFB8253A0FD2";   // of its pixel shader in game 4.0.13; an update changes it

ShaderBuild build = await Shaders.Compile("""
    cbuffer View : register(b0) { float4 view[376]; };
    cbuffer Primitive : register(b2) { float4 body[45]; };
    struct Input {
      float4 along : TEXCOORD10_centroid;
      float4 normal : TEXCOORD11_centroid;
      float2 picture[4] : TEXCOORD0;
      float4 fog : TEXCOORD7;
      float4 pixel : SV_Position;
      bool front : SV_IsFrontFace;
    };
    float4 main(Input input) : SV_Target0 {
      const float4 place = input.pixel.x * view[44] + input.pixel.y * view[45] + input.pixel.z * view[46] + view[47];
      const float3 eye = normalize(view[68].xyz - place.xyz / place.w);
      const float edge = 1 - abs(dot(normalize(input.normal.xyz), eye));
      const float opacity = 0.15f + 0.85f * edge * edge;
      return float4(body[27].rgb * opacity, opacity);          // row 27 is the first number of the script, see SetCustomPrimitiveDataVector4 below
    }
    """);
if (!build.Succeeded) { Print(build.Errors); return; }

USkeletalMeshComponent? copy = null;
UMaterial? material = null;
bool wasOff = false;
ShaderPatch? patch = null;
OnUnload("shader_example", () =>
{
    if (copy is not null && copy.IsValid()) copy.K2_DestroyComponent(copy);
    if (material is not null && material.IsValid()) material.bDisableDepthTest = wasOff;
    patch?.Remove();
});

// The patch comes first: only pipelines the game makes after it can be drawn with another shader. Blend.Over mixes the way the shader above writes its colour (times the opacity).
patch = Shaders.Patch(Digest, build.Code, new ShaderPass { Blend = ShaderBlend.Over, DepthTest = ShaderDepth.GreaterEqual });

await OnGameThread(() =>
{
    var character = (ACharacter)Player.Character;
    USkeletalMeshComponent mesh = character.Mesh;
    material = (UMaterial)ResourceSystem.Instance.Load<UMaterialInterface>(Material);
    wasOff = material.bDisableDepthTest;
    material.bDisableDepthTest = true;                          // another render state, so the game makes a new pipeline for the material; the pass above tests the depth all the same

    FTransform here = default;
    copy = (USkeletalMeshComponent)character.AddComponentByClass(USkeletalMeshComponent.StaticClass(), true, ref here, false);
    copy.SetSkeletalMesh(mesh.SkeletalMesh, false);
    copy.SetMasterPoseComponent(mesh, true);                    // it moves with the body
    copy.K2_AttachToComponent(mesh, new FName("None"), EAttachmentRule.SnapToTarget, EAttachmentRule.SnapToTarget, EAttachmentRule.SnapToTarget, true);
    copy.SetForcedLOD(1);                                       // always the finest one, or it flickers between two
    copy.SetCastShadow(false);
    for (int slot = 0; slot < copy.GetNumMaterials(); slot++)
    {
        bool isOutline = mesh.GetMaterial(slot).GetName().Contains("_OL");   // the hull of the game's black line: the body once more
        if (isOutline) copy.ShowMaterialSection(slot, slot, false, 0);
        copy.SetMaterial(slot, material);
    }
    copy.SetCustomPrimitiveDataVector4(0, new FVector4(0.1f, 0.6f, 1f, 1f));   // the colour, in row 27
});
await Task.Delay(1000);
Print(patch.State);                                             // Patched should be 1 and Uses should grow
```
