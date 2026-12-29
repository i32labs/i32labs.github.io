+++
title = 'Nebula.Rendering.Components'
url = '/nebula/api/rendering-components/'
summary = '''[`LightComponent`](/nebula/api/rendering-components/#lightcomponent), [`LightComponentType`](/nebula/api/rendering-components/#lightcomponenttype), [`Renderable`](/nebula/api/rendering-components/#renderable)'''
+++

## LightComponent {#lightcomponent}

```csharp
public record struct LightComponent : IDebugComponent, ISerializableComponent
```

A light, where the transform of the entity is where it is and what it points at.

| Member | Description |
| -- | -- |
| `LightComponent()` |  |
| `LightComponentType Type` |  |
| `Vector3 Color` | The color of the light, by default this is white. |
| `float Intensity` | The intensity of the light in lumens (spot and point), or lux (directional). |
| `float Range` | How far the light reaches. It fades out towards this, and is at about half brightness at a quarter of it. Keep it as short as possible, lights that don't reach a surface are a lot cheaper. |
| `float Radius` | How large the light itself is, as a sphere. Larger lights have larger highlights, and a softer edge between the lit and the dark side of an object. They aren't brighter, and their shadows stay the same. With 0 it's a single point. |
| `float OuterAngle` | The angle in degrees between the center of the cone and its edge, where the light has faded out. |
| `float InnerAngle` | The angle in degrees up to which the light is at full brightness. |
| `bool CastsShadows` | If objects cast shadows in this light. Only for spot lights so far, and the sun always has them. There is a limit to how many lights have shadows at once, see [`SceneRenderer.MaxLightShadows`](/nebula/api/rendering/#scenerenderer). |
| `float ShadowPriority` | How important the shadows are compared to those of other lights. With 2, a light is treated as if it was twice as large on screen, which also gives its shadows more detail. |
| `ReadOnlySpan<byte> SerializableName { get; }` |  |
| `static LightComponent Directional(Vector3 color, float intensity)` | Creates a directional light using lux. |
| `static LightComponent Point(Vector3 color, float intensity, float range, float radius = 0f)` | Creates a point light using lumens. |
| `static LightComponent Spot(Vector3 color, float intensity, float range, float outerAngle, float innerAngle = 0f, float radius = 0f)` | Creates a spot light using lumens. It points where its entity faces, which is +Z without any rotation. |
| `void RenderDebug(Entity entity)` |  |
| `void Serialize(Utf8JsonWriter writer)` |  |
| `static void Deserialize(ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer)` |  |

## LightComponentType {#lightcomponenttype}

```csharp
public enum LightComponentType
```

What shape a light has.

| Value | Description |
| -- | -- |
| `Directional` |  |
| `Spot` |  |
| `Point` |  |

## Renderable {#renderable}

```csharp
public struct Renderable : IDebugComponent
```

Shows a mesh with a material. Both stay loaded for as long as the entity uses them.

| Member | Description |
| -- | -- |
| `Renderable(Handle<Mesh> mesh, Handle<PbrMaterial> material)` | Shows a mesh with a material. Both stay loaded for as long as the entity uses them. |
| `Handle<Mesh> Mesh { get; }` |  |
| `Handle<PbrMaterial> Material { get; }` |  |
| `void Init(Entity self)` |  |
| `void SetMesh(Handle<Mesh> mesh)` | Shows another mesh, and releases the previous one. |
| `void SetMaterial(Handle<PbrMaterial> material)` | Uses another material, and releases the previous one. |
| `void Destroy()` |  |
| `void RenderDebug(Entity entity)` |  |
