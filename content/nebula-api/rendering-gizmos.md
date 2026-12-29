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
| `Vector3 Params { get; set; }` |  |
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

| Value | Description |
| -- | -- |
| `Box` | Represents a geometric box shape. Params for Box: (x: width, y: height, z: depth). |
| `Cone` | Represents a geometric cone shape. Params for cone: (x: radius, y: height). |
| `Count` | Total number of gizmo types. Useful for array allocations and shader loops. |
