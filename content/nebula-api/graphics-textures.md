+++
title = 'Nebula.Graphics.Textures'
url = '/nebula/api/graphics-textures/'
summary = '''[`TextureOptions`](/nebula/api/graphics-textures/#textureoptions)'''
+++

## TextureOptions {#textureoptions}

```csharp
public record struct TextureOptions
```

How a texture is imported from a file.

| Member | Description |
| -- | -- |
| `TextureOptions()` |  |
| `const ushort AllMips` | For [`TextureOptions.MipLevelCount`](/nebula/api/graphics-textures/#textureoptions), to have all of them down to a single pixel. |
| `GpuTextureFormat TextureFormat` |  |
| `ushort MipLevelCount` |  |
| `bool Compress` | If it's compressed when it's cooked, which takes a quarter of the memory but isn't exact. |
