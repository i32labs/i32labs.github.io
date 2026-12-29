+++
title = 'Nebula.Rendering.Materials'
url = '/nebula/api/rendering-materials/'
summary = '''[`MaterialAlphaMode`](/nebula/api/rendering-materials/#materialalphamode), [`MaterialShader`](/nebula/api/rendering-materials/#materialshader), [`PbrMaterial`](/nebula/api/rendering-materials/#pbrmaterial), [`WaterParams`](/nebula/api/rendering-materials/#waterparams)'''
+++

## MaterialAlphaMode {#materialalphamode}

```csharp
public enum MaterialAlphaMode
```

What the alpha of a material does. Billboards ignore it, they are always blended.

| Value | Description |
| -- | -- |
| `Opaque` | Nothing, everything is solid. |
| `Cutout` | Leaves out everything below [`PbrMaterial.AlphaCutoff`](/nebula/api/rendering-materials/#pbrmaterial), also in shadows. For leaves and fences. |
| `Transparent` | Shows what is behind it, from back to front by the center of each object. These have no shadow, and cost more than the others. |

## MaterialShader {#materialshader}

```csharp
public sealed class MaterialShader : IAsset
```

Draws materials in another way than [`PbrMaterial`](/nebula/api/rendering-materials/#pbrmaterial) does by itself, see [`PbrMaterial.Shader`](/nebula/api/rendering-materials/#pbrmaterial). For anything that isn't solid, such as water or a force field.

The file has to include `Nebula/Shaders/Scene/material.slang`, which has everything but the fragment shader. Add it to the assets when the game starts, as published games only have the shaders that exist by then.

| Member | Description |
| -- | -- |
| `MaterialShader(string label, string path, string entryPoint = "fragmentMain")` | `path`: The file with the fragment shader. |
| `string Label { get; }` | What it's called in the debug windows, and in tools such as RenderDoc. |
| `bool ReadsDepth { get; init; }` | If it uses `getRayBehind` or the depth of the scene in another way. That's what is solid, so everything that isn't has to be drawn in a pass of its own when one of these is visible. |
| `bool ReadsColor { get; init; }` | If it uses `getColorBehind`, for surfaces that bend the light. This includes [`MaterialShader.ReadsDepth`](/nebula/api/rendering-materials/#materialshader), and needs a copy of the screen when one of these is visible. That only has what is solid, so nothing else is visible through it. |
| `bool WritesDepth { get; init; }` | If effects such as fog and ambient occlusion are for its surface, instead of what is behind it. Nothing else that isn't solid is visible through it, so these are drawn first. |
| `static MaterialShader CreateWater()` | Water with small ripples, that reflects the sky and the sun and bends what is below. The alpha of [`PbrMaterial.DiffuseColor`](/nebula/api/rendering-materials/#pbrmaterial) is how much of what is below it is hidden after one meter, so shallow water is clear. It ignores all textures, and [`WaterParams`](/nebula/api/rendering-materials/#waterparams) are its parameters. It's meant for flat surfaces that are seen from above, the ripples don't move the mesh. Lights other than the sun don't reach it. |
| `void Destroy()` | Called when this specific instance of the asset is destroyed. |

## PbrMaterial {#pbrmaterial}

```csharp
public sealed class PbrMaterial : IAsset
```

What the surface of an object looks like.

| Member | Description |
| -- | -- |
| `PbrMaterial(string? label = null)` | Creates a plain white material without any textures. Add it to the assets to use it, which is also when its textures and shader have to exist. `label`: What it's called in the debug windows. |
| `string Label { get; }` | What it's called in the debug windows, its number unless it was given a name. |
| `bool IsLoading { get; }` | If any of its textures aren't there yet. Nothing with this material is shown until then. |
| `Vector4 DiffuseColor { get; set; }` |  |
| `Handle<GpuTexture> DiffuseTexture { get; set; }` | The diffuse texture. The material holds a reference to it for as long as it's assigned. |
| `SamplerType DiffuseSampler { get; set; }` |  |
| `Handle<GpuTexture> NormalTexture { get; set; }` | The normal texture. The material holds a reference to it for as long as it's assigned. Its green channel has to point up, as in OpenGL and glTF. Those for DirectX are lit from the wrong side. |
| `SamplerType NormalSampler { get; set; }` |  |
| `float Roughness { get; set; }` | How blurry reflections are, from 0 for a mirror to 1 for chalk. |
| `float Metallic { get; set; }` | Whether it's a metal (1) or not (0). Metals have no color of their own, [`PbrMaterial.DiffuseColor`](/nebula/api/rendering-materials/#pbrmaterial) is the color of what they reflect. Values in between are only for the transition from one to the other, such as at rust. |
| `Handle<GpuTexture> MetallicRoughnessTexture { get; set; }` | The roughness in the green channel and metallic in the blue one, as in glTF. The material holds a reference to it for as long as it's assigned. These are multiplied by [`PbrMaterial.Roughness`](/nebula/api/rendering-materials/#pbrmaterial) and [`PbrMaterial.Metallic`](/nebula/api/rendering-materials/#pbrmaterial), so set both to 1 to use the texture as it is. It has to be loaded without sRGB. |
| `SamplerType MetallicRoughnessSampler { get; set; }` |  |
| `Vector3 EmissiveColor { get; set; }` | The color of the light that comes from the surface itself, black for none. It doesn't light up anything around it. |
| `float EmissiveStrength { get; set; }` | How bright [`PbrMaterial.EmissiveColor`](/nebula/api/rendering-materials/#pbrmaterial) is. At 1 it's as bright as a surface of that color in full light. |
| `Handle<GpuTexture> EmissiveTexture { get; set; }` | Multiplied by [`PbrMaterial.EmissiveColor`](/nebula/api/rendering-materials/#pbrmaterial), which is black unless it's set. The material holds a reference to it for as long as it's assigned. |
| `SamplerType EmissiveSampler { get; set; }` |  |
| `MaterialAlphaMode AlphaMode { get; set; }` | What the alpha of [`PbrMaterial.DiffuseColor`](/nebula/api/rendering-materials/#pbrmaterial) and [`PbrMaterial.DiffuseTexture`](/nebula/api/rendering-materials/#pbrmaterial) does. It's opaque by default. When transparent, the color is for how clear the material is, so highlights stay as bright as on glass. The texture is for where there is any material, which makes highlights fade as well. |
| `float AlphaCutoff { get; set; }` | Everything with a lower alpha is left out with [`MaterialAlphaMode.Cutout`](/nebula/api/rendering-materials/#materialalphamode). |
| `bool IsDoubleSided { get; set; }` | Whether the back of surfaces is visible as well. For leaves, cloth and anything else without an inside. |
| `Handle<MaterialShader> Shader { get; set; }` | Draws it with another shader, which gets everything that is set here and [`PbrMaterial.SetParameters`](/nebula/api/rendering-materials/#pbrmaterial). It's never solid then, no matter what [`PbrMaterial.AlphaMode`](/nebula/api/rendering-materials/#pbrmaterial) is. The material holds a reference to it for as long as it's assigned. Only for static and skinned meshes, others are drawn without it. |
| `bool KeepsNormals { get; set; }` | Whether the back of double-sided surfaces has the same light as the front. For grass and leaves with normals that point up, which would be dark from one side otherwise. |
| `bool UsesSmallShadowFilter { get; set; }` | Whether it smooths the shadows of the sun less, which is a lot faster. For grass, leaves and anything else where nearly every pixel is next to a shadow, and the edges are too small to see how smooth they are. |
| `bool IsUnlit { get; set; }` | Whether it's shown in exactly its own color, no matter how much light there is. |
| `SamplerType Sampler { get; set; }` | How all of its textures are sampled. Each can also have its own, this gets the one of the diffuse texture. |
| `void SetParameters<T>(in T parameters)` | Sets what `getParameters` returns in its [`PbrMaterial.Shader`](/nebula/api/rendering-materials/#pbrmaterial), for up to 64 bytes. The struct there needs the same fields in the same order, which is checked during development. |
| `void SetMeshParameters<T>(in T parameters)` | Sets what `getParameters` returns for the vertices of a type of mesh that the game has added, see [`SceneRenderer.RegisterMeshType`](/nebula/api/rendering/#scenerenderer). Also up to 64 bytes, and separate from [`PbrMaterial.SetParameters`](/nebula/api/rendering-materials/#pbrmaterial) for any shader to work with any type of mesh. The fields aren't checked. |
| `void Destroy()` | Releases the material's references to its textures and shader. |

## WaterParams {#waterparams}

```csharp
public struct WaterParams
```

For materials with the shader from [`MaterialShader.CreateWater`](/nebula/api/rendering-materials/#materialshader), see [`PbrMaterial.SetParameters`](/nebula/api/rendering-materials/#pbrmaterial). The same as in `water.slang`.

| Member | Description |
| -- | -- |
| `float FoamDepth` | There is foam where the water is not as deep as this, such as at the shore and around objects. None by default. |
