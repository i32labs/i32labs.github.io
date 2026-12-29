+++
title = 'Nebula.UI.Debugging'
url = '/nebula/api/ui-debugging/'
summary = '''[`DebugUI`](/nebula/api/ui-debugging/#debugui)'''
+++

## DebugUI {#debugui}

```csharp
public sealed class DebugUI
```

A view for inspecting and changing a running app: its entities, assets and rendering settings. Also handles the ImGui frame, so apps can draw their own debug windows between [`DebugUI.BeginFrame`](/nebula/api/ui-debugging/#debugui) and [`DebugUI.Render`](/nebula/api/ui-debugging/#debugui).

| Member | Description |
| -- | -- |
| `DebugUI(NebulaEngine engine, SceneRenderer sceneRenderer)` | A view for inspecting and changing a running app: its entities, assets and rendering settings. Also handles the ImGui frame, so apps can draw their own debug windows between [`DebugUI.BeginFrame`](/nebula/api/ui-debugging/#debugui) and [`DebugUI.Render`](/nebula/api/ui-debugging/#debugui). |
| `bool IsVisible { get; set; }` | Whether the view is shown. Windows drawn by the app are not affected. |
| `bool ShowBoundingSpheres { get; set; }` | Whether the bounding spheres of what is in the world are shown. They stay where they were when turned on. |
| `void BeginFrame()` | Starts an ImGui frame. Call this at the start of [`IApp.Render`](/nebula/api/nebula/#iapp). |
| `void Render()` | Draws the view on top of everything else. Call this at the end of [`IApp.Render`](/nebula/api/nebula/#iapp), after something was rendered to the surface. |
| `void AddFrameTimeText(UIContext ui)` | Adds the frame rate and frame time to the current element. |
| `void AddPassTimeText(UIContext ui)` | Adds how long the GPU takes for each pass to the current element. Those that belong together are only a total, until it's pressed. The first line is the whole frame, and there are none until the first frames were measured. |
| `void AddBufferText(UIContext ui)` | Adds how much of the global buffers is used to the current element. |
