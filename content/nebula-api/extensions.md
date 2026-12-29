+++
title = 'Nebula.Extensions'
url = '/nebula/api/extensions/'
summary = '''[`HierarchyExtensions`](/nebula/api/extensions/#hierarchyextensions), [`RefExtensions`](/nebula/api/extensions/#refextensions), [`Utf8StringEx`](/nebula/api/extensions/#utf8stringex), [`WorldExtensions`](/nebula/api/extensions/#worldextensions)'''
+++

## HierarchyExtensions {#hierarchyextensions}

```csharp
public static class HierarchyExtensions
```

Finds the parent and children of an entity.

| Member | Description |
| -- | -- |
| `Entity GetParentWithComponent<T>(this Entity entity)` |  |
| `Entity GetChildWithComponent<T>(this Entity entity)` |  |
| `Entity GetChildWithTag<T>(this Entity entity)` |  |
| `Entity GetChild(this Entity entity)` |  |
| `ChildrenComponentEnumerator<T> GetChildrenWithComponent<T>(this Entity entity)` |  |
| `ChildrenTagEnumerator<T> GetChildrenWithTag<T>(this Entity entity)` |  |
| `DescendantsEnumerator GetChildren(this Entity entity)` |  |

## RefExtensions {#refextensions}

```csharp
public static class RefExtensions
```

For references to components.

| Member | Description |
| -- | -- |
| `static bool get_IsNull<T>(Ref<T> value)` | Gets is this ref points towards a null pointer. |

## Utf8StringEx {#utf8stringex}

```csharp
public static class Utf8StringEx
```

Formats text without allocating, such as for the interface.

| Member | Description |
| -- | -- |
| `static ReadOnlySpan<byte> Format(ref Utf8StringWriter<ArrayBufferWriter<byte>> format)` |  |

## WorldExtensions {#worldextensions}

```csharp
public static class WorldExtensions
```

Creates entities with everything they need, such as an object with a mesh and a material.

| Member | Description |
| -- | -- |
| `Entity InstantiateModel<T>(this World world, string name, Handle<Model> modelHandle, Handle<PbrMaterial> material, Transform3D transform, T meshType)` | Creates an entity with a child for each mesh of a model. |
| `Entity CreateRenderable(this World world, string name, Handle<Mesh> mesh, Handle<PbrMaterial> material, Transform3D transform, Entity? parent = default, bool castsShadows = true)` | Creates an entity that shows a mesh. `parent`: What it moves together with, `transform` is then relative to that. |
| `Entity CreateRenderable<T>(this World world, string name, Handle<Mesh> mesh, Handle<PbrMaterial> material, Transform3D transform, T meshType, Entity? parent = default, bool castsShadows = true)` | Creates an entity that shows a mesh of another type than [`MeshType.Static`](/nebula/api/rendering/#meshtype). Only faster than without `meshType`, as each mesh knows its type once it's loaded. `parent`: What it moves together with, `transform` is then relative to that. |
| `Entity CreateBody(this World world, string name, Handle<Mesh> mesh, Handle<PbrMaterial> material, Transform3D transform, PhysicsBody body)` | Creates an entity that shows a mesh and is part of the physics. |
| `Entity CreateSkinnedModel(this World world, string name, Handle<SkinnedModel> model, Handle<PbrMaterial> material, Transform3D transform, AnimationPlayer player)` | Creates an entity that shows a model with a skeleton, and plays an animation on it. If the model is still loading, it's shown once that is done. A box is shown if it can't be loaded. |
| `Entity CreatePivot(this World world, string name, Transform3D transform, Entity? parent = default)` | Creates something that can't be seen, for moving and hiding its children together. Its size also applies to them, so it must be the same in all directions if any are rotated. |
| `Entity CreateLight(this World world, string name, LightComponent light, Vector3 position, Quaternion? rotation = default, Entity? parent = default)` | Creates a light at a position. A directional light shines along `position` instead. |
| `Entity CreateParticles(this World world, string name, ParticleEmitter emitter, Vector3 position, Quaternion? rotation = default, Entity? parent = default)` |  |
| `Entity CreateSound(this World world, string name, AudioPlayer player, Vector3 position = default, Entity? parent = default)` | Creates something that can only be heard. |
