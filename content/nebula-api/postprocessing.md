+++
title = 'Nebula.PostProcessing'
url = '/nebula/api/postprocessing/'
summary = '''[`IPostProcessEffect`](/nebula/api/postprocessing/#ipostprocesseffect), [`PostProcessChain`](/nebula/api/postprocessing/#postprocesschain), [`PostProcessEffect<TInputs, TParam>`](/nebula/api/postprocessing/#postprocesseffect-2), [`SunView`](/nebula/api/postprocessing/#sunview)'''
+++

## IPostProcessEffect {#ipostprocesseffect}

```csharp
public interface IPostProcessEffect
```

Effects should only define their inputs, and output within the process method.

| Member | Description |
| -- | -- |
| `string Name { get; }` | Unique identifier for this effect. |
| `GpuTexture? OutputTexture { get; }` | What the last output of this effect was drawn to. The chain provides it, and effects after the ones that read it can draw to the same texture. Null for the last effect, which draws to the final target. |
| `GpuTextureFormat OutputFormat { get; }` | The format this effect has to draw to. |
| `bool IsForSurfaces { get; }` | If this changes the scene based on the depth or normal of its surfaces, such as fog. Particles have neither, so they are drawn on top of the output of the last effect like this. |
| `bool HasEffect { get; }` | If this changes anything with its current settings, it's skipped otherwise. It should only be different when a setting is, and not depend on where the camera looks, as the chain could need other textures each time. |
| `IEnumerable<string> GetRequiredInputs()` | Get all required input texture names. |
| `bool ValidateInputs(IReadOnlyDictionary<string, GpuTexture> inputs)` | Validate that all inputs are available. |
| `void ProcessToTarget(IGraphicsContext context, IReadOnlyDictionary<string, GpuTexture> textureInputs, GpuTexture target)` | Process the effect with the given inputs and write the output to the specified target. `textureInputs`: Named input textures. `target`: The final target to write the output image. |
| `void OnWindowResize(int width, int height)` | Called when the scene has another size, in pixels. That can be less than the window. |
| `void SetProjection(in Matrix4x4 projection)` | Called every frame with the projection of the camera, for effects that need to know where a pixel is. |
| `void SetSun(in SunView sun, float deltaTime)` | Called every frame with the sun, for effects that depend on it. `deltaTime`: In seconds since the last frame. |
| `void DrawDebugUI()` | What UI to render in the debug explorer for this effect (e.g., parameter sliders). |
| `void Destroy()` | Destroy resources used by this effect. |

## PostProcessChain {#postprocesschain}

```csharp
public sealed class PostProcessChain
```

Represents a chain of post-processing effects to be applied to rendered images.

| Member | Description |
| -- | -- |
| `int Count { get; }` | How many effects are executed, which are those that are enabled, needed and change something. |
| `TEffect Add<TEffect>(TEffect effect)` | Adds an effect after all others. If it has `SceneColor` as an input then it reads what they made of the scene, and whatever is added next continues from there. Use [`PostProcessEffect.MapInput`](/nebula/api/postprocessing/#postprocesseffect-2) before adding it for anything else. |
| `SSAOCombineEffect AddAmbientOcclusion(NebulaEngine engine)` | Adds the three effects for ambient occlusion, which darkens corners and where objects touch. Returns: The last one, which has the settings for how it looks. |
| `void SetEnabled(IPostProcessEffect effect, bool isEnabled)` | Turns an effect of this chain on or off, it's on after adding it. Effects that read its output get its first input instead while it's off, which is the scene for most of them. The last one that is on draws to the final target. Effects that only made something for those that are off, such as a blur of the ambient occlusion, aren't executed either. |
| `bool IsEnabled(IPostProcessEffect effect)` |  |
| `PostProcessChain RegisterOrUpdateTexture(string name, GpuTexture texture, bool canBeReused = false)` | Register an external texture (e.g., scene color, depth). `canBeReused`: If effects can draw to it once no other effect reads it anymore, which saves memory. It has to be drawn again every frame. |
| `void Execute(IGraphicsContext context, GpuTexture finalTarget)` | Execute the entire effect chain. |
| `void EnumerateEffects(Action<IPostProcessEffect> action)` |  |
| `GpuTexture? GetTexture(string name)` | Get a specific texture from the registry. Outputs only exist once the chain was executed, and could have been replaced by the output of a later effect by now. |
| `void OnWindowResize(NebulaEngine engine, int width, int height)` |  |
| `void SetProjection(in Matrix4x4 projection)` |  |
| `void Destroy()` |  |

## PostProcessEffect\<TInputs, TParam\> {#postprocesseffect-2}

```csharp
public abstract class PostProcessEffect<TInputs, TParam> : IPostProcessEffect
```

Base class for post-process effects with strongly-typed enum inputs

| Member | Description |
| -- | -- |
| `protected PostProcessEffect(NebulaEngine engine, string name, GpuTextureFormat outputFormat = GpuTextureFormat.Undefined)` | `name`: What other effects find the output by, so it has to be unique. `outputFormat`: By default it's the format of the scene. The last effect needs [`NebulaEngine.SurfaceFormat`](/nebula/api/nebula/#nebulaengine). |
| `protected readonly byte[] _byteName` |  |
| `protected SlangRenderPipeline Pipeline` |  |
| `protected IGraphicsContext GraphicsContext { get; }` |  |
| `protected ILogger Logger { get; }` |  |
| `protected TParam Params { get; set; }` |  |
| `protected GpuExtent3D SurfaceSize { get; set; }` |  |
| `protected ReadOnlySpan<GpuDependency> Dependencies { get; set; }` | What the effect reads. Setting it copies them, so parameters can change every frame without allocating. |
| `string Name { get; }` | Unique identifier for this effect. |
| `GpuTexture? OutputTexture { get; }` | What the last output of this effect was drawn to. The chain provides it, and effects after the ones that read it can draw to the same texture. Null for the last effect, which draws to the final target. |
| `virtual GpuTextureFormat OutputFormat { get; }` | The format this effect has to draw to. |
| `virtual bool IsForSurfaces { get; }` | If this changes the scene based on the depth or normal of its surfaces, such as fog. Particles have neither, so they are drawn on top of the output of the last effect like this. |
| `virtual bool HasEffect { get; }` | If this changes anything with its current settings, it's skipped otherwise. It should only be different when a setting is, and not depend on where the camera looks, as the chain could need other textures each time. |
| `protected SlangRenderPipeline CreatePipeline(string path, string entryPoint = "fragmentMain", GpuBlendState? blend = default)` | Creates a pipeline that draws to the whole screen, with the vertex shader from 'quad.slang'. `path`: A shader file, such as 'Assets/Shaders/vignette.slang'. `entryPoint`: The fragment shader in it. `blend`: By default it replaces what was there. |
| `void MapInput(TInputs input, string textureName)` | Makes an input read another texture, before adding the effect to a chain. By default it's the one with the same name, or for `SceneColor` the output of the last effect that changed it. `textureName`: The name of an effect, or one of the textures from the renderer. |
| `protected GpuTexture GetInput(TInputs input, IReadOnlyDictionary<string, GpuTexture> availableTextures)` | Get the texture for a specific input. |
| `bool ValidateInputs(IReadOnlyDictionary<string, GpuTexture> inputs)` | Validate that all inputs are available. |
| `IEnumerable<string> GetRequiredInputs()` | Get all required input texture names. |
| `virtual void OnWindowResize(int width, int height)` | Called when the scene has another size, in pixels. That can be less than the window. |
| `virtual void SetProjection(in Matrix4x4 projection)` | Called every frame with the projection of the camera, for effects that need to know where a pixel is. |
| `virtual void SetSun(in SunView sun, float deltaTime)` | Called every frame with the sun, for effects that depend on it. `deltaTime`: In seconds since the last frame. |
| `protected abstract void RebuildParams(IReadOnlyDictionary<string, GpuTexture> availableTextures)` | Sets [`PostProcessEffect.Params`](/nebula/api/postprocessing/#postprocesseffect-2) and [`PostProcessEffect.Dependencies`](/nebula/api/postprocessing/#postprocesseffect-2). Called each time before drawing, so it must not allocate. |
| `virtual void ProcessToTarget(IGraphicsContext context, IReadOnlyDictionary<string, GpuTexture> availableTextures, GpuTexture target)` | Process the effect with the given inputs and write the output to the specified target. `textureInputs`: Named input textures. `target`: The final target to write the output image. |
| `virtual void DrawDebugUI()` | What UI to render in the debug explorer for this effect (e.g., parameter sliders). |
| `virtual void Destroy()` | Destroy resources used by this effect. |

## SunView {#sunview}

```csharp
public readonly record struct SunView
```

The sun as the camera sees it, for effects that depend on it. That's the first directional light, like for shadows and the [`Sky`](/nebula/api/rendering/#sky).

| Member | Description |
| -- | -- |
| `SunView(Vector3 Direction, Vector3 Light, float Glow, float Size, float Height)` | The sun as the camera sees it, for effects that depend on it. That's the first directional light, like for shadows and the [`Sky`](/nebula/api/rendering/#sky). `Direction`: Towards the sun, relative to the camera. X is to the right, Y is up and the camera looks along -Z. `Light`: Its color multiplied by its intensity and [`Sky.SunVisibility`](/nebula/api/rendering/#sky), 0 without a sun. `Glow`: See [`Sky.SunGlow`](/nebula/api/rendering/#sky), 0 without a sky. `Size`: See [`Sky.SunSize`](/nebula/api/rendering/#sky), 0 without a sky. `Height`: From 1 for straight above to -1 for straight below, it is at the horizon with 0. |
| `Vector3 Direction { get; init; }` | Towards the sun, relative to the camera. X is to the right, Y is up and the camera looks along -Z. |
| `Vector3 Light { get; init; }` | Its color multiplied by its intensity and [`Sky.SunVisibility`](/nebula/api/rendering/#sky), 0 without a sun. |
| `float Glow { get; init; }` | See [`Sky.SunGlow`](/nebula/api/rendering/#sky), 0 without a sky. |
| `float Size { get; init; }` | See [`Sky.SunSize`](/nebula/api/rendering/#sky), 0 without a sky. |
| `float Height { get; init; }` | From 1 for straight above to -1 for straight below, it is at the horizon with 0. |
| `bool TryGetScreenPosition(in Matrix4x4 projection, out Vector2 position)` | Gets where the sun is on the screen, from (0, 0) at the top left to (1, 1). It can be outside of it. Returns: False if it's behind the camera, or if there is no perspective. It would be in the same direction everywhere then. |
