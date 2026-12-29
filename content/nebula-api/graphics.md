+++
title = 'Nebula.Graphics'
url = '/nebula/api/graphics/'
summary = '''[`ComparisonSamplerType`](/nebula/api/graphics/#comparisonsamplertype), [`SamplerType`](/nebula/api/graphics/#samplertype)'''
+++

## ComparisonSamplerType {#comparisonsamplertype}

```csharp
public enum ComparisonSamplerType : uint
```

| Value | Description |
| -- | -- |
| `ShadowLinear` | For standard PCF (Percentage Closer Filtering) shadows. Uses 'Less' comparison and Linear filtering to smooth shadow edges. |
| `ShadowPoint` | For hard shadows or specific depth-based masks. Uses 'Less' comparison and Point (Nearest) filtering. |

## SamplerType {#samplertype}

```csharp
public enum SamplerType : uint
```

The type of sampler to use for a given texture.

| Value | Description |
| -- | -- |
| `LinearRepeat` | Default for world geometry, PBR maps. |
| `LinearClamp` | Skyboxes, UI textures with gradients. |
| `LinearMirrorRepeat` | Water Shaders, Atmospheric Scattering. |
| `NearestRepeat` | Pixel art, data-driven masks. |
| `NearestClamp` | G-Buffer reading, UI icons, look-up tables. |
