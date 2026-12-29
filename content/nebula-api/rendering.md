+++
title = 'Nebula.Rendering'
url = '/nebula/api/rendering/'
summary = '''[`MaterialVariant`](/nebula/api/rendering/#materialvariant), [`MeshType`](/nebula/api/rendering/#meshtype), [`RenderPassType`](/nebula/api/rendering/#renderpasstype), [`RenderPipelineRegistry<TPass>`](/nebula/api/rendering/#renderpipelineregistry-1), [`SceneRenderer`](/nebula/api/rendering/#scenerenderer), [`Sky`](/nebula/api/rendering/#sky), [`SlangComputePipeline`](/nebula/api/rendering/#slangcomputepipeline), [`SlangPipeline<TPipeline>`](/nebula/api/rendering/#slangpipeline-1), [`SlangRenderPipeline`](/nebula/api/rendering/#slangrenderpipeline)'''
+++

## MaterialVariant {#materialvariant}

```csharp
public enum MaterialVariant : byte
```

What needs another pipeline for the same type of mesh.

| Value | Description |
| -- | -- |
| `None` |  |
| `Cutout` |  |
| `DoubleSided` |  |
| `Transparent` | Not drawn with the others, but on its own with [`RenderPassType.Transparent`](/nebula/api/rendering/#renderpasstype). |
| `Loading` | Not drawn at all until its textures are there. |

## MeshType {#meshtype}

```csharp
public enum MeshType : uint
```

What the vertices of a mesh look like, which decides the pipelines that draw it. Games can add their own with [`SceneRenderer.RegisterMeshType`](/nebula/api/rendering/#scenerenderer).

| Value | Description |
| -- | -- |
| `Static` |  |
| `Skinned` |  |
| `Billboard` |  |

## RenderPassType {#renderpasstype}

```csharp
public enum RenderPassType
```

A pass of the [`SceneRenderer`](/nebula/api/rendering/#scenerenderer) that draws meshes.

| Value | Description |
| -- | -- |
| `Scene` |  |
| `Pre` |  |
| `Shadow` |  |
| `LightShadow` | Shadows of lights that aren't as far away as the sun. |
| `Transparent` | After everything else, from back to front. For [`MaterialVariant.DoubleSided`](/nebula/api/rendering/#materialvariant) it draws only the back of objects, right before their front. |

## RenderPipelineRegistry\<TPass\> {#renderpipelineregistry-1}

```csharp
public sealed class RenderPipelineRegistry<TPass>
```

Knows what each type of mesh is drawn with, in each pass.

| Member | Description |
| -- | -- |
| `void RegisterPipeline<TMeshType>(TPass pass, TMeshType meshTypeId, SlangRenderPipeline pipeline, MaterialVariant variant = MaterialVariant.None)` | Draws a type of mesh with a pipeline in one of the passes. [`SceneRenderer.RegisterMeshType`](/nebula/api/rendering/#scenerenderer) does this for all of them. `variant`: Materials without a pipeline for their variant use the one for none. |
| `void Dispose()` |  |

## SceneRenderer {#scenerenderer}

```csharp
public sealed class SceneRenderer
```

Renders every [`Renderable`](/nebula/api/rendering-components/#renderable) in a world as seen by its camera, with shadows and post-processing. Create one in [`IApp.Initialize`](/nebula/api/nebula/#iapp) before loading meshes, add effects to [`SceneRenderer.PostProcessing`](/nebula/api/rendering/#scenerenderer), and call the other methods from the matching ones on [`IApp`](/nebula/api/nebula/#iapp).

| Member | Description |
| -- | -- |
| `SceneRenderer(NebulaEngine engine)` |  |
| `RenderPipelineRegistry<RenderPassType> Pipelines { get; }` | The pipelines used for each pass and mesh type. Register more to render your own mesh types. |
| `PostProcessChain PostProcessing { get; }` | The effects that turn the rendered scene into the final image. At least one is needed, as the scene itself is never shown directly. Effects can use the textures `SceneColor`, `SceneDepth`, `SceneNormal` and `SSAORot`, none of which are multisampled. |
| `ParticleSystem Particles { get; }` | The particles of every [`ParticleEmitter`](/nebula/api/rendering-particles/#particleemitter) in the world. |
| `Sky? Sky { get; set; }` | What is behind everything in the scene, black if it's null. |
| `Vector3 AmbientColor { get; set; }` | The color of the light that comes from everywhere. |
| `float AmbientIntensity { get; set; }` | How bright the light that comes from everywhere is. Without it anything that no light reaches is black. |
| `float ShadowDistance { get; set; }` | How far from the camera there are shadows. Closer shadows have more detail when this is shorter. |
| `int MaxLightShadows { get; set; }` | How many lights other than the sun can have shadows at once, at most `RenderConstants.MaxLightShadows`. The ones that are the largest on screen are used, see [`LightComponent.CastsShadows`](/nebula/api/rendering-components/#lightcomponent). |
| `float DetailScale { get; set; }` | How much detail objects have at a distance. Lower values switch to simpler versions of a mesh earlier, and `Single.PositiveInfinity` never does. |
| `bool ShowShadowCascades { get; set; }` | Gives each shadow cascade another color, for debugging. |
| `void RegisterMeshType<TVertex, TMeshType>(TMeshType meshType, IVertexProcessor vertexProcessor, string path)` | Adds a type of mesh with vertices of its own, which is then drawn like any other: with all materials, light, shadows and effects. Call this in [`IApp.Initialize`](/nebula/api/nebula/#iapp), before creating or loading any of these meshes. To draw it in a completely different way, add it to the [`VertexLayoutRegistry`](/nebula/api/registry/#vertexlayoutregistry) and give [`SceneRenderer.Pipelines`](/nebula/api/rendering/#scenerenderer) a pipeline for each pass instead. `meshType`: From 3 to 31, as the engine has the ones before. `path`: The shader that says where each vertex is. It has to include `Nebula/Shaders/Scene/mesh.slang`, which explains the rest. |
| `void Resize(int width, int height)` | Matches the scene textures and effects to the size of the window. |
| `void LateUpdate(World world, float deltaTime)` | Sends the camera and everything that changed since the last frame to the GPU. Call it from [`IApp.LateUpdate`](/nebula/api/nebula/#iapp), once everything has moved. |
| `void Render(GpuTexture surfaceTexture, GpuTexture? multiSampleTexture)` | Renders the scene to `surfaceTexture`. `multiSampleTexture`: What to render to before resolving, null when multisampling is off. |
| `void Dispose()` |  |

## Sky {#sky}

```csharp
public sealed class Sky
```

What is behind everything else: a gradient with the sun and stars. Set it on [`SceneRenderer.Sky`](/nebula/api/rendering/#scenerenderer), and change it at any time to follow the time of day. The sun is wherever the directional light comes from, and has its color.

It doesn't light the scene. The ambient color has to be changed separately, to match it.

| Member | Description |
| -- | -- |
| `Vector3 ZenithColor { get; set; }` | The color straight up. |
| `Vector3 HorizonColor { get; set; }` | The color just above the horizon. |
| `Vector3 GroundColor { get; set; }` | The color below the horizon, where there is nothing else. |
| `float SunSize { get; set; }` | How large the sun is, as the angle in degrees from one side to the other. The real one is only about half a degree, but looks larger as it's so bright. With 0 there is none. |
| `float SunGlow { get; set; }` | How bright the sky is around the sun, compared to the light of the sun. |
| `float SunVisibility { get; set; }` | How much of the sun can be seen, from 0 for none to 1. With less, it's behind clouds: it also glows less in the sky and in fog, and has a weaker lens flare. Its light on objects stays the same. |
| `float StarBrightness { get; set; }` | How bright the stars are. They are above everything else in the sky, so this should be 0 during the day. |
| `bool HasHorizon { get; set; }` | Whether there is a ground below. Without one, such as in space, the zenith color and stars are in every direction. |

## SlangComputePipeline {#slangcomputepipeline}

```csharp
public abstract class SlangComputePipeline : SlangPipeline<GpuComputePipeline>
```

A pipeline with shaders from a file. It's created again when that changes, or any other file that it includes.

That happens in the background, as compiling can take a while. Until it's done, and if there is an error in it, the previous one is used.

| Member | Description |
| -- | -- |
| `protected SlangComputePipeline(IGraphicsContext graphicsContext, ILogger logger, string moduleName, string path, string entryPoint)` | Creates a new instance of the [`SlangComputePipeline`](/nebula/api/rendering/#slangcomputepipeline) class. `moduleName`: The module name for this shader. Also used for debugging. `path`: The path for this shader. `entryPoint`: The entry point of the compute shader. |
| `string EntryPoint { get; }` | Gets the compute entry point for the compute shader. |
| `protected abstract GpuComputePipeline CreatePipeline(IGraphicsContext graphicsContext, GpuShaderModule computeShader)` |  |

## SlangPipeline\<TPipeline\> {#slangpipeline-1}

```csharp
public abstract class SlangPipeline<TPipeline>
```

A pipeline with shaders from a file. It's created again when that changes, or any other file that it includes.

That happens in the background, as compiling can take a while. Until it's done, and if there is an error in it, the previous one is used.

| Member | Description |
| -- | -- |
| `string Label { get; }` | Gets the label / module name of this pipeline. |
| `string Path { get; }` | Gets the path for this shader. |
| `TPipeline Pipeline { get; }` | Gets the pipeline itself, which is created the first time. It can be another one in each frame, so don't keep it. Only for the main thread. |
| `protected virtual uint SampleCount { get; }` | How many samples the targets that it draws to have. The pipeline is created again before it's used with another one. |
| `protected virtual GpuPolygonMode PolygonMode { get; }` | Whether it fills triangles or only draws their edges. A change is handled in the same way. |
| `protected IGraphicsContext GraphicsContext { get; }` |  |
| `protected void Reload()` | Creates the pipeline again in the background. Does nothing if it wasn't needed yet. |
| `void Destroy()` |  |

## SlangRenderPipeline {#slangrenderpipeline}

```csharp
public abstract class SlangRenderPipeline : SlangPipeline<GpuRenderPipeline>
```

A pipeline with shaders from a file. It's created again when that changes, or any other file that it includes.

That happens in the background, as compiling can take a while. Until it's done, and if there is an error in it, the previous one is used.

| Member | Description |
| -- | -- |
| `protected SlangRenderPipeline(IGraphicsContext graphicsContext, ILogger logger, string moduleName, string path, string vertexEntryPoint, string? fragmentEntryPoint, IDictionary<string, string>? definitions = null, string? vertexPath = null)` | Creates a new instance of the [`SlangRenderPipeline`](/nebula/api/rendering/#slangrenderpipeline) class. `moduleName`: The module name for this shader. Also used for debugging. `path`: The path for this shader. `vertexEntryPoint`: The entry point of the vertex shader. `fragmentEntryPoint`: The entry point of the fragment shader. `vertexPath`: The file with the vertex shader, if it's another one. What they pass on has to be the same. |
| `string VertexEntryPoint { get; }` | Gets the vertex entry point for the shader. Set to an empty string to disable the vertex shader. |
| `string? FragmentEntryPoint { get; }` | Get the fragment entry point for the shader. Set to a null or empty string to disable the fragment shader. |
| `protected abstract GpuRenderPipeline CreatePipeline(IGraphicsContext graphicsContext, GpuShaderModule vertexShader, GpuShaderModule? fragmentShader)` |  |
