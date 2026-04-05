# Asset Pipeline

How RimWorld loads and manages textures, sounds, materials, and graphics.

## Texture Loading

### File Requirements

- **Location**: `Textures/` directory (or version-specific via LoadFolders).
- **Formats**: PNG (recommended, supports transparency), JPG, PSD, DDS.
- **Namespace**: All textures from all mods share a single namespace. The lookup key is the path relative to `Textures/`, without the file extension.
- **Naming**: Always use a unique subfolder (e.g., `Textures/MyMod/`) to avoid collisions with vanilla or other mods.

```
Textures/
  MyMod/
    Items/
      Widget.png          -> lookup path: "MyMod/Items/Widget"
    Buildings/
      Generator.png       -> lookup path: "MyMod/Buildings/Generator"
    UI/
      Icon.png            -> lookup path: "MyMod/UI/Icon"
```

### Standard Sizes

| Use Case | Size | Notes |
|---|---|---|
| Single-tile item | 64x64 px | Transparent background |
| Multi-tile building | 64px per tile | e.g., 2x3 = 128x192 |
| UI icons / gizmos | 24x24 to 64x64 px | |
| Apparel overlays | 128x128 px | Layered on pawn body |
| Preview images | 640x360 px | Mod manager preview |

### ContentFinder

`ContentFinder<T>` is the primary API for loading textures at runtime. It searches all loaded mod content.

```csharp
using UnityEngine;
using Verse;

// Load a texture (returns null if not found, logs warning)
Texture2D tex = ContentFinder<Texture2D>.Get("MyMod/Items/Widget");

// Load without logging a warning on failure
Texture2D tex = ContentFinder<Texture2D>.Get("MyMod/Items/Widget",
    reportFailure: false);

// Load all textures matching a prefix (for multi-frame animations, etc.)
List<Texture2D> textures = ContentFinder<Texture2D>.GetAllInFolder("MyMod/Anim");
```

**Performance note**: `ContentFinder<Texture2D>.Get()` can be expensive with large mod lists (1.6+). Cache the result -- never call it per-tick or per-frame.

### Loading Textures in StaticConstructorOnStartup

Texture loading must happen on the main thread. `StaticConstructorOnStartup` is the standard location:

```csharp
[StaticConstructorOnStartup]
public static class MyTextures
{
    // Static fields initialized in static constructor
    public static readonly Texture2D IconShield =
        ContentFinder<Texture2D>.Get("MyMod/UI/ShieldIcon");
    public static readonly Texture2D IconSword =
        ContentFinder<Texture2D>.Get("MyMod/UI/SwordIcon");
    public static readonly Texture2D OverlayGlow =
        ContentFinder<Texture2D>.Get("MyMod/Overlays/Glow");
}
```

---

## Graphic System

RimWorld's graphic system abstracts texture rendering into `Graphic` objects that handle rotation, scaling, coloring, and material management.

### GraphicData (XML)

`GraphicData` defines how a thing is rendered, specified in ThingDef XML:

```xml
<graphicData>
  <texPath>MyMod/Buildings/Generator</texPath>
  <graphicClass>Graphic_Single</graphicClass>
  <drawSize>(2,2)</drawSize>
  <color>(0.5, 0.5, 0.5)</color>
  <colorTwo>(1, 0, 0)</colorTwo>
  <shaderType>CutoutComplex</shaderType>
  <shadowData>
    <volume>(0.8, 0.5, 0.8)</volume>
    <offset>(0, 0, -0.1)</offset>
  </shadowData>
</graphicData>
```

### Graphic Classes

| Class | Description | Texture Files |
|---|---|---|
| `Graphic_Single` | One static texture for all rotations | `TextureName.png` |
| `Graphic_Multi` | Different textures per cardinal direction | `_north.png`, `_south.png`, `_east.png`, `_west.png` |
| `Graphic_StackCount` | Different textures based on stack size | `_a.png` (1), `_b.png` (small stack), `_c.png` (large stack) |
| `Graphic_Random` | Randomly selects one of multiple textures | `TextureName1.png`, `TextureName2.png`, ... |
| `Graphic_Appearances` | Different textures based on stuff (material) | By stuff category |
| `Graphic_Terrain` | For terrain textures | Atlas-based |
| `Graphic_Flicker` | Alternates textures (e.g., fire) | Multiple frames |
| `Graphic_Linked` | Auto-connects to adjacent similar structures | Atlas with connection variants |
| `Graphic_MealVariants` | For meal graphic variety | Multiple variants |

### Graphic_Multi File Layout

For a building at `texPath="MyMod/Buildings/Generator"`:

```
Textures/
  MyMod/
    Buildings/
      Generator_north.png
      Generator_south.png
      Generator_east.png
      Generator_west.png
```

If `_west.png` is omitted, the east texture is mirrored automatically.

### GraphicDatabase (Code)

Load graphics programmatically via `GraphicDatabase`:

```csharp
using UnityEngine;
using Verse;

// Get a single graphic
Graphic graphic = GraphicDatabase.Get<Graphic_Single>(
    path: "MyMod/Items/Widget",
    shader: ShaderDatabase.Cutout,
    drawSize: new Vector2(1f, 1f),
    color: Color.white);

// Get a multi-directional graphic
Graphic graphic = GraphicDatabase.Get<Graphic_Multi>(
    path: "MyMod/Buildings/Generator",
    shader: ShaderDatabase.CutoutComplex,
    drawSize: new Vector2(2f, 2f),
    color: Color.white,
    colorTwo: Color.red);
```

### Graphic Instance Methods

```csharp
// Get the material for a specific rotation
Material mat = graphic.MatAt(Rot4.South);
Material mat = graphic.MatSingle; // For Graphic_Single

// Draw at a position
graphic.Draw(drawPos: thing.DrawPos,
    rot: thing.Rotation,
    thing: thing);

// Get a copy with different color
Graphic recolored = graphic.GetColoredVersion(
    shader: ShaderDatabase.CutoutComplex,
    newColor: Color.blue,
    newColorTwo: Color.yellow);
```

---

## Shader System

RimWorld uses Unity shaders, accessed through `ShaderDatabase`.

### Common Shaders

| Shader | Description | Use Case |
|---|---|---|
| `ShaderDatabase.Cutout` | Standard cutout transparency | Most items and buildings |
| `ShaderDatabase.CutoutComplex` | Two-color cutout (color + colorTwo) | Stuff-colored items |
| `ShaderDatabase.Transparent` | Full alpha transparency | Overlays, effects |
| `ShaderDatabase.TransparentPostLight` | Transparent, drawn after lighting | Glow effects |
| `ShaderDatabase.Mote` | For mote particles | Particles, effects |
| `ShaderDatabase.MoteGlow` | Glowing mote | Glowing particles |
| `ShaderDatabase.MetaOverlay` | Meta overlay rendering | Zone overlays |
| `ShaderDatabase.WorldOverlayTransparent` | World map transparent | World map features |
| `ShaderDatabase.TerrainHard` | Hard-edged terrain | Stone floors |
| `ShaderDatabase.TerrainFade` | Fade-edged terrain | Natural terrain |

### ShaderType in XML

The `<shaderType>` element in `<graphicData>` maps to shader names:

```xml
<shaderType>Cutout</shaderType>
<shaderType>CutoutComplex</shaderType>
<shaderType>Transparent</shaderType>
<shaderType>TransparentPostLight</shaderType>
```

---

## Material System

### MaterialPool

`MaterialPool` caches and provides `Material` instances. Materials combine a shader with a texture and properties.

```csharp
using UnityEngine;
using Verse;

// Get a material from the pool
Material mat = MaterialPool.MatFrom(
    texPath: "MyMod/Items/Widget",
    shader: ShaderDatabase.Cutout);

// With color
Material mat = MaterialPool.MatFrom(
    texPath: "MyMod/Items/Widget",
    shader: ShaderDatabase.CutoutComplex,
    color: Color.red);

// Full control via MaterialRequest
MaterialRequest req = new MaterialRequest
{
    mainTex = ContentFinder<Texture2D>.Get("MyMod/Items/Widget"),
    shader = ShaderDatabase.Cutout,
    color = Color.white,
    colorTwo = Color.red,
    renderQueue = 3500
};
Material mat = MaterialPool.MatFrom(req);
```

### MaterialRequest Fields

| Field | Type | Description |
|---|---|---|
| `mainTex` | `Texture2D` | Primary texture |
| `shader` | `Shader` | Rendering shader |
| `color` | `Color` | Primary color tint |
| `colorTwo` | `Color` | Secondary color (for CutoutComplex) |
| `maskTex` | `Texture2D` | Mask texture for two-color shaders |
| `renderQueue` | `int` | Render order (-1 for default) |

---

## Sound System

### SoundDef Structure

Sounds are defined in XML as `SoundDef` entries, typically in `Defs/SoundDefs/`.

```xml
<SoundDef>
  <defName>MyMod_ZapSound</defName>
  <sustain>false</sustain>
  <subSounds>
    <li>
      <grains>
        <li Class="AudioGrain_Clip">
          <!-- Path relative to mod root, WITHOUT extension -->
          <clipPath>Sounds/MyMod/Effects/Zap</clipPath>
        </li>
      </grains>
      <volumeRange>20~30</volumeRange>
      <pitchRange>0.9~1.1</pitchRange>
    </li>
  </subSounds>
</SoundDef>
```

### Sound Types

| Type | `<sustain>` | Description |
|---|---|---|
| One-shot | `false` | Plays once and stops (gunfire, UI clicks) |
| Sustainer | `true` | Continuous loop with start/end (fire crackling, machine hum) |

### SubSoundDef Properties

```xml
<subSounds>
  <li>
    <grains>
      <li Class="AudioGrain_Clip">
        <clipPath>Sounds/MyMod/Effects/Zap</clipPath>
      </li>
      <!-- Multiple grains: randomly selects one -->
      <li Class="AudioGrain_Clip">
        <clipPath>Sounds/MyMod/Effects/Zap2</clipPath>
      </li>
    </grains>
    <volumeRange>20~30</volumeRange>
    <pitchRange>0.9~1.1</pitchRange>
    <!-- Distance-based attenuation -->
    <distRange>0~50</distRange>
    <!-- Repeat interval for sustainers -->
    <repeatMode>Repeat</repeatMode>
    <startDelayRange>0~0</startDelayRange>
  </li>
</subSounds>
```

### AudioGrain Types

| Class | Description |
|---|---|
| `AudioGrain_Clip` | Standard audio clip from file |
| `AudioGrain_Silence` | A period of silence |
| `AudioGrain_Folder` | All clips from a folder (random selection) |

### Playing Sounds in Code

```csharp
using Verse;
using Verse.Sound;

// Play a one-shot sound at a position
SoundDef.Named("MyMod_ZapSound").PlayOneShot(
    new TargetInfo(position, map));

// Play a one-shot sound without position (UI sounds)
SoundDef.Named("MyMod_ClickSound").PlayOneShotOnCamera();

// Via DefOf reference
MyDefOf.MyMod_ZapSound.PlayOneShot(
    new TargetInfo(thing.Position, thing.Map));

// Start a sustainer (must hold the reference to stop it)
Sustainer sustainer = MyDefOf.MyMod_HumSound.TrySpawnSustainer(
    SoundInfo.InMap(thing));

// Stop a sustainer
sustainer?.End();
```

### Sustainer Management Pattern

```csharp
public class CompHumming : ThingComp
{
    private Sustainer sustainer;

    public override void CompTick()
    {
        if (ShouldHum())
        {
            if (sustainer == null || sustainer.Ended)
            {
                sustainer = MyDefOf.MyMod_HumSound.TrySpawnSustainer(
                    SoundInfo.InMap(parent));
            }
            sustainer?.Maintain();
        }
        else
        {
            sustainer?.End();
            sustainer = null;
        }
    }

    public override void PostDeSpawn(Map map)
    {
        base.PostDeSpawn(map);
        sustainer?.End();
        sustainer = null;
    }
}
```

---

## Audio File Guidelines

- **Formats**: `.wav` (uncompressed, best quality), `.ogg` (compressed, smaller size), `.mp3` (supported but `.ogg` preferred).
- **Sample rate**: 44100 Hz standard.
- **Path**: Referenced by path relative to the mod root directory, without the file extension.
- **Organization**: Use a unique subfolder under `Sounds/` (e.g., `Sounds/MyMod/`).
- **In-game editor**: RimWorld includes a real-time SoundDef editor in Dev Mode for adjusting volume, pitch, and other parameters without restarting.

---

## Texture Compression and VRAM

- Textures loaded by RimWorld are automatically compressed in GPU memory by Unity.
- DDS format textures include pre-generated mipmaps (LOD levels for different camera distances).
- For heavily textured mods, consider texture atlasing to reduce draw calls.
- RimWorld 1.6 uses a static atlas baking step during loading that combines textures for performance.
- Large mod lists can exhaust VRAM if many high-resolution textures are loaded simultaneously.

---

## Custom Rendering

### Drawing in CompDraw / PostDraw

```csharp
public override void PostDraw()
{
    base.PostDraw();

    // Draw a texture at the thing's position
    Vector3 drawPos = parent.DrawPos;
    drawPos.y = AltitudeLayer.MetaOverlays.AltitudeFor();

    Matrix4x4 matrix = Matrix4x4.TRS(
        drawPos,
        Quaternion.identity,
        new Vector3(1f, 1f, 1f));

    Graphics.DrawMesh(
        MeshPool.plane10,
        matrix,
        MaterialPool.MatFrom("MyMod/Overlays/Glow",
            ShaderDatabase.TransparentPostLight),
        layer: 0);
}
```

### MeshPool

Pre-built meshes for common sizes:

```csharp
MeshPool.plane10  // 1x1 unit quad
MeshPool.plane14  // 1.4x1.4 unit quad (pawn-size)
MeshPool.plane20  // 2x2 unit quad
// etc.
```

### GenDraw Utilities

```csharp
// Draw a targeting overlay
GenDraw.DrawRadiusRing(center, radius);

// Draw field edges around cells
GenDraw.DrawFieldEdges(cellList);

// Draw a line between two points
GenDraw.DrawLineBetween(from, to);

// Draw a target highlight
GenDraw.DrawTargetHighlight(target);
```
