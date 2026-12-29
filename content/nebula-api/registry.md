+++
title = 'Nebula.Registry'
url = '/nebula/api/registry/'
summary = '''[`SerializableComponentRegistry`](/nebula/api/registry/#serializablecomponentregistry), [`VertexLayoutRegistry`](/nebula/api/registry/#vertexlayoutregistry)'''
+++

## SerializableComponentRegistry {#serializablecomponentregistry}

```csharp
public class SerializableComponentRegistry
```

The components that can be written to JSON and read again.

| Member | Description |
| -- | -- |
| `static SerializableComponentRegistry Instance { get; }` |  |
| `void Register<T>()` |  |
| `void ExecuteSerialize(ISerializableComponent component, Utf8JsonWriter writer)` |  |
| `void ExecuteDeserialize(string componentName, ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer)` |  |

## SerializableComponentRegistry.DeserializeDelegate {#serializablecomponentregistry-deserializedelegate}

```csharp
public delegate void SerializableComponentRegistry.DeserializeDelegate(ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer);
```

## VertexLayoutRegistry {#vertexlayoutregistry}

```csharp
public sealed class VertexLayoutRegistry
```

Knows which vertices belong to each type of mesh.

| Member | Description |
| -- | -- |
| `void Register<TVertex, TEnumType>(TEnumType id, IVertexProcessor? vertexProcessor = null)` | Adds a type of mesh without anything that draws it, see [`SceneRenderer.RegisterMeshType`](/nebula/api/rendering/#scenerenderer). |
| `void AssertRegistered(uint layoutId)` |  |
| `uint GetId<TVertex>()` |  |
| `bool TryGetId(string name, out uint id)` | Finds the ID of a layout by the name that it has in its enum. |
| `int GetCount()` |  |
| `VertexLayoutRegistry.VertexLayoutInfo GetLayoutInfo(uint layoutId)` |  |

## VertexLayoutRegistry.VertexLayoutInfo {#vertexlayoutregistry-vertexlayoutinfo}

```csharp
public class VertexLayoutRegistry.VertexLayoutInfo
```

| Member | Description |
| -- | -- |
| `VertexLayoutInfo(string name, Type vertexType, uint vertexStride, IVertexProcessor? vertexProcessor)` |  |
| `string Name { get; }` |  |
| `Type VertexType { get; }` |  |
| `uint VertexStride { get; }` |  |
| `IVertexProcessor? VertexProcessor { get; }` |  |
