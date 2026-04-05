# 07 - UI System

Reference documentation for RimWorld's user interface system, covering windows, widgets, gizmos, inspector tabs, and mod settings.

## Contents

| Document | Description |
|---|---|
| [Window System](window-system.md) | `Window` class lifecycle, `WindowStack` management, `Dialog_MessageBox`, `FloatMenu`, modal/non-modal patterns, sizing and positioning, `WindowLayer` |
| [Widgets and Drawing](widgets-drawing.md) | `Widgets` class (labels, buttons, checkboxes, sliders, text fields, scroll views), `Listing_Standard` for forms, `Text` class for fonts, Rect layout patterns, `TooltipHandler`, color management |
| [Gizmo System](gizmo-system.md) | `Gizmo` base class, `Command_Action`, `Command_Toggle`, `Command_Target`, `Designator`, `GetGizmos()` overrides, gizmo grouping and ordering, icon loading |
| [Inspector Tabs](inspector-tabs.md) | `InspectTabBase` / `ITab` system, custom tab implementation, XML registration, `MainTabWindow` and `MainButtonDef`, built-in tab reference |
| [Mod Settings UI](mod-settings-ui.md) | `Mod.DoSettingsWindowContents()`, `ModSettings` / `ExposeData()`, Scribe serialization, multi-tab settings, complex data types, localization |

## Key Classes by Namespace

### Verse

| Class | Purpose |
|---|---|
| `Window` | Abstract base for all UI windows |
| `WindowStack` | Manages open windows, input routing, rendering order |
| `Widgets` | Static methods for drawing UI controls (buttons, labels, checkboxes, etc.) |
| `Text` | Global font, anchor, and word-wrap state management |
| `Listing` / `Listing_Standard` | Vertical-flow layout system for forms |
| `Gizmo` | Abstract base for bottom-bar interactive icons |
| `Command` | Visual gizmo with icon, label, hotkey |
| `Command_Action` | Click-to-execute gizmo |
| `Command_Toggle` | Toggle gizmo with checkbox |
| `Command_Target` | Targeting-mode gizmo |
| `InspectTabBase` | Abstract base for inspector tabs |
| `Dialog_MessageBox` | Message dialog with buttons |
| `Dialog_NodeTree` | Branching dialogue tree dialog |
| `TooltipHandler` | Register and display tooltips |
| `TabDrawer` | Draw tab headers |
| `TabRecord` | Tab header data |
| `Mod` | Base class for mod entry point; provides settings UI |
| `ModSettings` | Serializable settings container |

### RimWorld

| Class | Purpose |
|---|---|
| `ITab` | Inspector tab for the inspect pane |
| `MainTabWindow` | Bottom-bar tab window (Architect, Work, etc.) |
| `MainButtonDef` | Definition for a main tab button |
| `Designator` | Map-targeting command (architect tools) |
| `GizmoGridDrawer` | Renders the gizmo grid |
| `FloatMenu` | Context/popup menu |
| `FloatMenuOption` | Single option in a float menu |
| `InspectPaneUtility` | Inspect pane helpers |

### UnityEngine (relevant)

| Class | Purpose |
|---|---|
| `GUI` | Core IMGUI drawing (`BeginGroup`, `EndGroup`, `color`, etc.) |
| `GUILayout` | Auto-layout IMGUI (rarely used in RimWorld) |
| `Rect` | 2D rectangle for positioning |
| `Vector2` | 2D point/size |
| `Texture2D` | Image textures for icons |
| `Color` | RGBA color values |
| `Event` | Current input event |
| `TextAnchor` | Text alignment enum |

## Architecture Notes

- RimWorld uses Unity's **Immediate Mode GUI** (IMGUI). All rendering is done imperatively every frame. There is no retained scene graph or component tree.
- **Global state** (`Text.Font`, `Text.Anchor`, `GUI.color`) must be saved and restored after modifications.
- `Widgets.BeginScrollView` / `EndScrollView` calls must always be balanced. Mismatches corrupt the entire GUI rendering.
- Gizmos are collected each frame from selected objects via `GetGizmos()` / `CompGetGizmosExtra()`.
- ITabs are registered per-ThingDef in XML via `<inspectorTabs>`.
- Mod settings are auto-serialized by the Scribe system and stored in the user's Config directory.
