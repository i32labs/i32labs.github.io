+++
title = 'Nebula.Meshing.Vertices'
url = '/nebula/api/meshing-vertices/'
summary = '''[`ISkinnedVertex`](/nebula/api/meshing-vertices/#iskinnedvertex), [`SkinnedVertex`](/nebula/api/meshing-vertices/#skinnedvertex), [`Vertex2D`](/nebula/api/meshing-vertices/#vertex2d), [`Vertex3D`](/nebula/api/meshing-vertices/#vertex3d)'''
+++

## ISkinnedVertex {#iskinnedvertex}

```csharp
public interface ISkinnedVertex
```

States that a vertex supports skinning for skeletal animation

| Member | Description |
| -- | -- |
| `void AddBoneData(uint boneIndex, float weight)` |  |
| `void NormalizeBoneWeights()` |  |

## SkinnedVertex {#skinnedvertex}

```csharp
public struct SkinnedVertex : ISkinnedVertex
```

A 3D vertex that supports skinning for skeletal animation

| Member | Description |
| -- | -- |
| `Vector3 Position` |  |
| `Vector3 Normal` |  |
| `Vector2 UV` |  |
| `Vector4 Color` |  |
| `Vector3 Tangent` |  |
| `Vector4ui BoneIndices` |  |
| `Vector4 BoneWeights` |  |
| `void AddBoneData(uint boneIndex, float weight)` |  |
| `void NormalizeBoneWeights()` | Makes the weights add up to 1, which not every model does. Otherwise the vertex is moved towards the center of the world, except on screen where the perspective cancels it out. Then shadows and lights are wrong. |

## Vertex2D {#vertex2d}

```csharp
public struct Vertex2D
```

A basic Vertex2D to use for your project. You can implement your own, but by default, primitive 2d shapes will use this vertex

| Member | Description |
| -- | -- |
| `Vector2 Position` |  |
| `Vector2 Normal` |  |
| `Vector2 UV` |  |
| `Vector4 Color` |  |

## Vertex3D {#vertex3d}

```csharp
public struct Vertex3D
```

A basic Vertex3D to use for your project. You can implement your own, but by default, primitive 3d shapes will use this vertex

| Member | Description |
| -- | -- |
| `Vector3 Position` |  |
| `Vector3 Normal` |  |
| `Vector2 UV` |  |
| `Vector4 Color` |  |
| `Vector3 Tangent` |  |
