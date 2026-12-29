+++
title = 'Nebula.PostProcessing.Effects'
url = '/nebula/api/postprocessing-effects/'
summary = '''[`BilateralFilterEffect`](/nebula/api/postprocessing-effects/#bilateralfiltereffect), [`BloomEffect`](/nebula/api/postprocessing-effects/#bloomeffect), [`FogEffect`](/nebula/api/postprocessing-effects/#fogeffect), [`HDREffect`](/nebula/api/postprocessing-effects/#hdreffect), [`LensFlareEffect`](/nebula/api/postprocessing-effects/#lensflareeffect), [`LensFlareStyle`](/nebula/api/postprocessing-effects/#lensflarestyle), [`RetroEffect`](/nebula/api/postprocessing-effects/#retroeffect), [`SSAOCombineEffect`](/nebula/api/postprocessing-effects/#ssaocombineeffect), [`SSAOEffect`](/nebula/api/postprocessing-effects/#ssaoeffect)'''
+++

## BilateralFilterEffect {#bilateralfiltereffect}

```csharp
public sealed class BilateralFilterEffect : PostProcessEffect<BilateralFilterEffect.Inputs, BilateralFilterEffect.BilateralFilterParams>
```

Blurs an image, but not across the edges of objects. Used for ambient occlusion.

| Member | Description |
| -- | -- |
| `BilateralFilterEffect(NebulaEngine engine, string name = "BilateralFilter")` |  |
| `float SpatialSigma { get; set; }` | Spatial sigma (controls distance-based falloff). |
| `float RangeSigma { get; set; }` | Range sigma (controls value-based falloff). Low values keep more detail, but also more noise. Edges between surfaces are kept by [`BilateralFilterEffect.DepthThreshold`](/nebula/api/postprocessing-effects/#bilateralfiltereffect) already. |
| `int Radius { get; set; }` | Filter radius in pixels. |
| `float DepthThreshold { get; set; }` | How far something can be off the surface to still be blurred with it, in world units. |

## BilateralFilterEffect.BilateralFilterParams {#bilateralfiltereffect-bilateralfilterparams}

```csharp
public struct BilateralFilterEffect.BilateralFilterParams
```

Params for the bilateral filter

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> InputTextureIndex` |  |
| `DescriptorHandle<GpuTexture> DepthTextureIndex` |  |
| `float SpatialSigma` |  |
| `float RangeSigma` |  |
| `int Radius` |  |
| `float DepthThreshold` |  |
| `float Width` |  |
| `float Height` |  |
| `int DirectionX` |  |
| `int DirectionY` |  |
| `float DepthScale` |  |
| `float DepthOffset` |  |
| `uint IsPerspective` |  |

## BilateralFilterEffect.Inputs {#bilateralfiltereffect-inputs}

```csharp
public enum BilateralFilterEffect.Inputs
```

Input slots for bilateral filter

| Value | Description |
| -- | -- |
| `SceneColor` | The input color texture. |
| `SceneDepth` | Optional: Depth texture for depth-aware filtering. |

## BloomEffect {#bloomeffect}

```csharp
public sealed class BloomEffect : PostProcessEffect<BloomEffect.Inputs, BloomEffect.BloomParams>
```

Makes everything bright glow, by spreading a bit of its light over what is around it. It has to come before [`HDREffect`](/nebula/api/postprocessing-effects/#hdreffect), afterwards there is nothing brighter than white.

| Member | Description |
| -- | -- |
| `BloomEffect(NebulaEngine engine, string name = "Bloom")` |  |
| `float Intensity { get; set; }` | How much of the light is spread, from 0 to 1. With 0 it's off, and costs nothing. |
| `float Spread { get; set; }` | How far the light is spread, from 0 for a small and bright glow to 1 for a large and faint one. |

## BloomEffect.BloomParams {#bloomeffect-bloomparams}

```csharp
public struct BloomEffect.BloomParams
```

Params for all passes of the bloom effect

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> InputTextureIndex` |  |
| `DescriptorHandle<GpuTexture> BloomTextureIndex` |  |
| `float TexelWidth` |  |
| `float TexelHeight` |  |
| `float Amount` |  |
| `uint LimitBrightness` |  |

## BloomEffect.Inputs {#bloomeffect-inputs}

```csharp
public enum BloomEffect.Inputs
```

Input slots for the bloom effect

| Value | Description |
| -- | -- |
| `SceneColor` | The input color texture, which can be brighter than white. |

## FogEffect {#fogeffect}

```csharp
public sealed class FogEffect : PostProcessEffect<FogEffect.Inputs, FogEffect.FogParams>
```

Makes everything fade into a color in the distance, which hides where the world ends. Towards the sun it glows as much as the [`Sky`](/nebula/api/rendering/#sky) does there. It has to come before [`BloomEffect`](/nebula/api/postprocessing-effects/#bloomeffect) and [`HDREffect`](/nebula/api/postprocessing-effects/#hdreffect).

Transparent objects have the fog of what is behind them, except for water and others that write depth. Particles have their own.

| Member | Description |
| -- | -- |
| `FogEffect(NebulaEngine engine, string name = "Fog")` |  |
| `float Distance { get; set; }` | How far away something is when hardly anything of it is visible, in world units. With 0 there is no fog. |
| `Vector3 Color { get; set; }` | Should be the same as [`Sky.HorizonColor`](/nebula/api/rendering/#sky), for there to be no edge between them. |

## FogEffect.FogParams {#fogeffect-fogparams}

```csharp
public struct FogEffect.FogParams
```

Params for the fog effect

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> ColorTextureIndex` |  |
| `DescriptorHandle<GpuTexture> DepthTextureIndex` |  |
| `Vector3 Color` |  |
| `float Density` |  |
| `Vector2 ViewScale` |  |
| `float DepthScale` |  |
| `float DepthOffset` |  |
| `uint IsPerspective` |  |
| `Vector3 SunDirection` |  |
| `Vector3 SunGlow` |  |

## FogEffect.Inputs {#fogeffect-inputs}

```csharp
public enum FogEffect.Inputs
```

Input slots for the fog effect

| Value | Description |
| -- | -- |
| `SceneColor` | The input color texture. |
| `SceneDepth` | The depth of the scene. |

## HDREffect {#hdreffect}

```csharp
public sealed class HDREffect : PostProcessEffect<HDREffect.Inputs, HDREffect.HDRParams>
```

Makes the colors of the scene fit on the screen. Usually comes last.

| Member | Description |
| -- | -- |
| `HDREffect(NebulaEngine engine, string name = "HDR")` |  |
| `bool IsToneMapped { get; set; }` | Whether bright light is made darker until it fits on the screen, which also changes all other colors a bit. Turn this off for 2D games and others without light, to get exactly the colors of their textures. |

## HDREffect.HDRParams {#hdreffect-hdrparams}

```csharp
public struct HDREffect.HDRParams
```

params for the HDR effect

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> ColorTextureIndex` |  |
| `uint IsToneMapped` |  |

## HDREffect.Inputs {#hdreffect-inputs}

```csharp
public enum HDREffect.Inputs
```

Input slots for HDR effect

| Value | Description |
| -- | -- |
| `SceneColor` | The input color texture. |

## LensFlareEffect {#lensflareeffect}

```csharp
public sealed class LensFlareEffect : PostProcessEffect<LensFlareEffect.Inputs, LensFlareEffect.LensFlareParams>
```

Draws glare, rays and reflections of a lens around the sun, for as much of it as is visible. It needs a [`Sky`](/nebula/api/rendering/#sky) with a sun, and has to come after [`BloomEffect`](/nebula/api/postprocessing-effects/#bloomeffect) and before [`HDREffect`](/nebula/api/postprocessing-effects/#hdreffect).

| Member | Description |
| -- | -- |
| `LensFlareEffect(NebulaEngine engine, string name = "LensFlare", string? path = null)` | `path`: A shader to use instead, for something that can't be done with a [`LensFlareStyle`](/nebula/api/postprocessing-effects/#lensflarestyle). It has to include `Nebula/Shaders/PostProcessing/flare.slang`. |
| `LensFlareStyle Style { get; set; }` |  |

## LensFlareEffect.Inputs {#lensflareeffect-inputs}

```csharp
public enum LensFlareEffect.Inputs
```

Input slots for the lens flare effect

| Value | Description |
| -- | -- |
| `SceneColor` | The input color texture, which can be brighter than white. |
| `SceneDepth` | The depth of the scene, the sun is only visible where there is nothing. |

## LensFlareEffect.LensFlareParams {#lensflareeffect-lensflareparams}

```csharp
public struct LensFlareEffect.LensFlareParams
```

Params for the lens flare effect, the same as in flare.slang

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> ColorTexture` |  |
| `DescriptorHandle<GpuTexture> VisibilityTexture` |  |
| `Vector2 SunPosition` |  |
| `float AspectRatio` |  |
| `float Hardness` |  |
| `Vector3 Light` |  |
| `float Glare` |  |
| `float GlareSize` |  |
| `float Rays` |  |
| `float RayLength` |  |
| `uint RayCount` |  |
| `float Ghosts` |  |
| `uint GhostCount` |  |
| `uint GhostSides` |  |
| `float Halo` |  |
| `float Streak` |  |
| `float SunRadius` |  |

## LensFlareStyle {#lensflarestyle}

```csharp
public sealed record LensFlareStyle
```

What a [`LensFlareEffect`](/nebula/api/postprocessing-effects/#lensflareeffect) looks like. Start with one of these and change what you need, such as `LensFlareStyle.Stylised with { GhostSides = 5 }`. All sizes are parts of the height of the screen.

| Member | Description |
| -- | -- |
| `static LensFlareStyle Realistic { get; }` | A soft glare with hardly visible rays, like bright light looks to the eye. There is hardly any sign of a lens. |
| `static LensFlareStyle Stylised { get; }` | Flat shapes with hard edges, like in a cartoon. |
| `float Intensity { get; init; }` | How bright all of it is. |
| `Vector3 Color { get; init; }` | Multiplied with the color of the sun. |
| `float Hardness { get; init; }` | From 0 for everything being soft, to 1 for flat shapes with an edge. |
| `float Glare { get; init; }` | How bright the light right around the sun is. |
| `float GlareSize { get; init; }` |  |
| `float Rays { get; init; }` | How bright the rays that come out of the sun are. |
| `int RayCount { get; init; }` |  |
| `float RayLength { get; init; }` |  |
| `float Halo { get; init; }` | How bright the ring in the colors of a rainbow around the sun is. |
| `float Ghosts { get; init; }` | How bright the shapes are that are in a line from the sun through the center of the screen. These are reflections within a lens, so there are none without a camera. |
| `int GhostCount { get; init; }` | At most 8. |
| `int GhostSides { get; init; }` | How many sides each of them has, less than 3 for circles. |
| `float Streak { get; init; }` | How bright the blue line across the screen is, like with the lenses that are used for films. |

## RetroEffect {#retroeffect}

```csharp
public sealed class RetroEffect : PostProcessEffect<RetroEffect.Inputs, RetroEffect.RetroParams>
```

Makes the scene look like an old screen, with large pixels and a slight curve.

| Member | Description |
| -- | -- |
| `RetroEffect(NebulaEngine engine, string name = "Retro")` |  |

## RetroEffect.Inputs {#retroeffect-inputs}

```csharp
public enum RetroEffect.Inputs
```

Input slots for HDR effect

| Value | Description |
| -- | -- |
| `SceneColor` | The input color texture. |

## RetroEffect.RetroParams {#retroeffect-retroparams}

```csharp
public struct RetroEffect.RetroParams
```

params for the HDR effect

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> ColorTextureIndex` |  |
| `Vector2 ScreenSize` |  |

## SSAOCombineEffect {#ssaocombineeffect}

```csharp
public sealed class SSAOCombineEffect : PostProcessEffect<SSAOCombineEffect.Inputs, SSAOCombineEffect.SSAOCombineParams>
```

Darkens the scene by the ambient occlusion, see [`PostProcessChain.AddAmbientOcclusion`](/nebula/api/postprocessing/#postprocesschain).

| Member | Description |
| -- | -- |
| `SSAOCombineEffect(NebulaEngine engine, string name = "SSAOCombine")` |  |
| `float Scale { get; set; }` |  |
| `float Bias { get; set; }` | Added to the brightness of occluded areas, which hides weak occlusion. |
| `bool ShowOcclusion { get; set; }` | Shows only the occlusion instead of the scene, for tuning it. |

## SSAOCombineEffect.Inputs {#ssaocombineeffect-inputs}

```csharp
public enum SSAOCombineEffect.Inputs
```

Input slots for SSAO effect

| Value | Description |
| -- | -- |
| `SceneColor` | The input color texture. |
| `SSAO` | The input SSAO texture. |

## SSAOCombineEffect.SSAOCombineParams {#ssaocombineeffect-ssaocombineparams}

```csharp
public struct SSAOCombineEffect.SSAOCombineParams
```

Params for the SSAO combine effect

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> ScreenTextureIndex` |  |
| `DescriptorHandle<GpuTexture> SSAOTextureIndex` |  |
| `float Scale` |  |
| `float Bias` |  |
| `uint ShowOcclusion` |  |

## SSAOEffect {#ssaoeffect}

```csharp
public sealed class SSAOEffect : PostProcessEffect<SSAOEffect.Inputs, SSAOEffect.SSAOParams>
```

Finds out where little light gets to, such as in corners. This only creates the occlusion, see [`PostProcessChain.AddAmbientOcclusion`](/nebula/api/postprocessing/#postprocesschain).

| Member | Description |
| -- | -- |
| `SSAOEffect(NebulaEngine engine, string name = "SSAO")` |  |
| `float Bias { get; set; }` |  |
| `float Radius { get; set; }` | How far away something can be to cause occlusion, in world units. |
| `float OccScale { get; set; }` |  |
| `float AttScale { get; set; }` |  |
| `float DistScale { get; set; }` |  |

## SSAOEffect.Inputs {#ssaoeffect-inputs}

```csharp
public enum SSAOEffect.Inputs
```

Input slots for SSAO effect

| Value | Description |
| -- | -- |
| `SceneNormal` |  |
| `SceneDepth` |  |
| `SSAORot` |  |

## SSAOEffect.SSAOParams {#ssaoeffect-ssaoparams}

```csharp
public struct SSAOEffect.SSAOParams
```

Params for the SSAO effect

| Member | Description |
| -- | -- |
| `DescriptorHandle<GpuTexture> DepthTextureIndex` |  |
| `DescriptorHandle<GpuTexture> NormalTextureIndex` |  |
| `DescriptorHandle<GpuTexture> RotTextureIndex` |  |
| `float ViewScaleX` |  |
| `float ViewScaleY` |  |
| `float Bias` |  |
| `float Radius` |  |
| `float OccScale` |  |
| `float AttScale` |  |
| `float DistScale` |  |
| `float DepthScale` |  |
| `float DepthOffset` |  |
| `uint IsPerspective` |  |
| `float OutputWidth` |  |
| `float OutputHeight` |  |
| `uint SampleCount` |  |
