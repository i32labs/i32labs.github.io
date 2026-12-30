+++
title = 'Nebula.Rendering.Gizmos'
url = '/nebula/api/rendering-gizmos/'
summary = '''[`GizmoComponent`](/nebula/api/rendering-gizmos/#gizmocomponent), [`GizmoType`](/nebula/api/rendering-gizmos/#gizmotype)'''
+++

## GizmoComponent {#gizmocomponent}

```csharp
public record struct GizmoComponent : IDebugComponent, ISerializableComponent
```

Draws a simple shape around an entity, for debugging.

| Member | Description |
| -- | -- |
| `GizmoComponent(GizmoType Type, Vector3 Params, Vector3 Color)` | Draws a simple shape around an entity, for debugging. |
| `GizmoType Type { get; set; }` |  |
| `Vector3 Params { get; set; }` | The size, see [`GizmoType`](/nebula/api/rendering-gizmos/#gizmotype) for what each number means. |
| `Vector3 Color { get; set; }` |  |
| `ReadOnlySpan<byte> SerializableName { get; }` |  |
| `void Init(Entity self)` |  |
| `void Destroy()` |  |
| `void RenderDebug(Entity entity)` |  |
| `void Serialize(Utf8JsonWriter writer)` |  |
| `static void Deserialize(ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer)` |  |

## GizmoType {#gizmotype}

```csharp
public enum GizmoType : uint
```

The shape of a [`GizmoComponent`](/nebula/api/rendering-gizmos/#gizmocomponent). Each value says what the numbers in its size stand for.

All of them are made of lines that are a pixel wide, and move with the transform of their entity.

| Value | Description |
| -- | -- |
| `Box` | A box with its width, height and depth. |
| `Sphere` | A sphere, as one circle around each axis. X is the radius. |
| `Cone` | A cone with its tip at the top. X is the radius and Y the height. |
| `Cylinder` | A cylinder standing upright. X is the radius and Y the height. |
| `Line` | A line from the entity to this position, which is relative to the entity. |
| `Circle` | A circle lying flat, such as for the range of something. X is the radius. |
| `Quad` | An upright rectangle that faces Z. X is the width and Y the height. |
| `Count` | How many shapes there are, this isn't one itself. |
