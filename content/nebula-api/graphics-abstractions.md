+++
title = 'Nebula.Graphics.Abstractions'
url = '/nebula/api/graphics-abstractions/'
summary = '''[`ColorInfo`](/nebula/api/graphics-abstractions/#colorinfo), [`ComputePass`](/nebula/api/graphics-abstractions/#computepass), [`DepthInfo`](/nebula/api/graphics-abstractions/#depthinfo), [`DepthResolveMode`](/nebula/api/graphics-abstractions/#depthresolvemode), [`DescriptorHandle<T>`](/nebula/api/graphics-abstractions/#descriptorhandle-1), [`DescriptorType`](/nebula/api/graphics-abstractions/#descriptortype), [`DispatchArguments`](/nebula/api/graphics-abstractions/#dispatcharguments), [`DrawIndexedArguments`](/nebula/api/graphics-abstractions/#drawindexedarguments), [`GpuAlphaMode`](/nebula/api/graphics-abstractions/#gpualphamode), [`GpuBlendComponent`](/nebula/api/graphics-abstractions/#gpublendcomponent), [`GpuBlendFactor`](/nebula/api/graphics-abstractions/#gpublendfactor), [`GpuBlendOperation`](/nebula/api/graphics-abstractions/#gpublendoperation), [`GpuBlendState`](/nebula/api/graphics-abstractions/#gpublendstate), [`GpuBuffer`](/nebula/api/graphics-abstractions/#gpubuffer), [`GpuBufferInfo`](/nebula/api/graphics-abstractions/#gpubufferinfo), [`GpuBufferUsage`](/nebula/api/graphics-abstractions/#gpubufferusage), [`GpuBufferWriteType`](/nebula/api/graphics-abstractions/#gpubufferwritetype), [`GpuColorTarget`](/nebula/api/graphics-abstractions/#gpucolortarget), [`GpuColorWrites`](/nebula/api/graphics-abstractions/#gpucolorwrites), [`GpuCompareFunction`](/nebula/api/graphics-abstractions/#gpucomparefunction), [`GpuComputePassInfo`](/nebula/api/graphics-abstractions/#gpucomputepassinfo), [`GpuComputePipeline`](/nebula/api/graphics-abstractions/#gpucomputepipeline), [`GpuComputePipelineInfo`](/nebula/api/graphics-abstractions/#gpucomputepipelineinfo), [`GpuCullMode`](/nebula/api/graphics-abstractions/#gpucullmode), [`GpuDependency`](/nebula/api/graphics-abstractions/#gpudependency), [`GpuDepthTarget`](/nebula/api/graphics-abstractions/#gpudepthtarget), [`GpuExtent3D`](/nebula/api/graphics-abstractions/#gpuextent3d), [`GpuFrontFace`](/nebula/api/graphics-abstractions/#gpufrontface), [`GpuHeapType`](/nebula/api/graphics-abstractions/#gpuheaptype), [`GpuImageCopyView`](/nebula/api/graphics-abstractions/#gpuimagecopyview), [`GpuIndexFormat`](/nebula/api/graphics-abstractions/#gpuindexformat), [`GpuPassTime`](/nebula/api/graphics-abstractions/#gpupasstime), [`GpuPolygonMode`](/nebula/api/graphics-abstractions/#gpupolygonmode), [`GpuPrimitiveTopology`](/nebula/api/graphics-abstractions/#gpuprimitivetopology), [`GpuRenderPassInfo`](/nebula/api/graphics-abstractions/#gpurenderpassinfo), [`GpuRenderPipeline`](/nebula/api/graphics-abstractions/#gpurenderpipeline), [`GpuRenderPipelineInfo`](/nebula/api/graphics-abstractions/#gpurenderpipelineinfo), [`GpuResource`](/nebula/api/graphics-abstractions/#gpuresource), [`GpuSampler`](/nebula/api/graphics-abstractions/#gpusampler), [`GpuShaderModule`](/nebula/api/graphics-abstractions/#gpushadermodule), [`GpuStencilOperation`](/nebula/api/graphics-abstractions/#gpustenciloperation), [`GpuStencilState`](/nebula/api/graphics-abstractions/#gpustencilstate), [`GpuTexture`](/nebula/api/graphics-abstractions/#gputexture), [`GpuTextureDimension`](/nebula/api/graphics-abstractions/#gputexturedimension), [`GpuTextureFormat`](/nebula/api/graphics-abstractions/#gputextureformat), [`GpuTextureInfo`](/nebula/api/graphics-abstractions/#gputextureinfo), [`GpuTextureLayout`](/nebula/api/graphics-abstractions/#gputexturelayout), [`GpuTextureReadback`](/nebula/api/graphics-abstractions/#gputexturereadback), [`GpuTextureUsage`](/nebula/api/graphics-abstractions/#gputextureusage), [`GpuUsage`](/nebula/api/graphics-abstractions/#gpuusage), [`GpuVertexFormat`](/nebula/api/graphics-abstractions/#gpuvertexformat), [`GpuVertexStepMode`](/nebula/api/graphics-abstractions/#gpuvertexstepmode), [`GraphicsContextExtensions`](/nebula/api/graphics-abstractions/#graphicscontextextensions), [`IGraphicsContext`](/nebula/api/graphics-abstractions/#igraphicscontext), [`IPass`](/nebula/api/graphics-abstractions/#ipass), [`LiteDescriptorHandle<T>`](/nebula/api/graphics-abstractions/#litedescriptorhandle-1), [`LoadOp`](/nebula/api/graphics-abstractions/#loadop), [`RenderPass`](/nebula/api/graphics-abstractions/#renderpass), [`ResourceDescriptor<T>`](/nebula/api/graphics-abstractions/#resourcedescriptor-1), [`ShaderMode`](/nebula/api/graphics-abstractions/#shadermode), [`ShaderTarget`](/nebula/api/graphics-abstractions/#shadertarget), [`StoreOp`](/nebula/api/graphics-abstractions/#storeop), [`TextureFormatExtensions`](/nebula/api/graphics-abstractions/#textureformatextensions), [`VertexAttribute`](/nebula/api/graphics-abstractions/#vertexattribute), [`VertexLayoutInfo`](/nebula/api/graphics-abstractions/#vertexlayoutinfo)'''
+++

## ColorInfo {#colorinfo}

```csharp
public struct ColorInfo
```

What a pipeline expects of a texture that it draws to. The format has to be the one of the texture in the pass.

| Member | Description |
| -- | -- |
| `ColorInfo()` |  |
| `GpuTextureFormat Format` |  |
| `GpuBlendState? Blend` |  |
| `GpuColorWrites WriteMask` |  |

## ComputePass {#computepass}

```csharp
public readonly ref struct ComputePass : IPass
```

Runs compute shaders. Dispose it at the end of the pass.

| Member | Description |
| -- | -- |
| `void BindPipeline(GpuComputePipeline pipeline)` | Binds the specified GPU compute pipeline to the command list, setting the pipeline state for subsequent compute operations. Call this method before issuing compute dispatch commands to ensure the correct pipeline state is applied. Binding a new pipeline replaces any previously set pipeline state on the command list. `pipeline`: The GPU compute pipeline to bind. Must not be null. Specifies the pipeline state to be used for compute commands. |
| `void SetConstants(ReadOnlySpan<byte> data, uint offset = 0)` |  |
| `void SetConstants<T>(ReadOnlySpan<T> data, uint elementOffset = 0)` |  |
| `void SetConstant<T>(ref T data)` |  |
| `void SetConstantBuffer(uint index, GpuBuffer buffer)` | Sets the constant buffer at the specified index to the provided GPU buffer. Ensure that the specified GPU buffer is valid and bound before calling this method. An exception may be thrown if the index is out of range or if the buffer is not compatible with the shader stage. `index`: The zero-based index of the constant buffer to set. Must be within the valid range of available constant buffer slots for the shader stage. `buffer`: The GPU buffer to assign as the constant buffer. This buffer must be properly initialized and compatible with the shader stage that will use it. |
| `void Dispatch(uint threadGroupCountX, uint threadGroupCountY, uint threadGroupCountZ)` | Dispatches a compute shader for execution with the specified number of thread groups in each dimension. This method is typically used in graphics programming to initiate the execution of a compute shader on the GPU. Ensure that the command list is properly configured and that all required resources are bound before calling this method. The total number of threads executed is determined by the product of the thread group counts and the thread group size defined in the compute shader. `threadGroupCountX`: The number of thread groups to dispatch in the X dimension. Must be greater than zero. `threadGroupCountY`: The number of thread groups to dispatch in the Y dimension. Must be greater than zero. `threadGroupCountZ`: The number of thread groups to dispatch in the Z dimension. Must be greater than zero. |
| `void DispatchIndirect(GpuBuffer indirectBuffer, ulong indirectOffset)` | Executes a compute shader dispatch command using arguments read from the specified GPU buffer at the given offset. Use this method to perform indirect compute dispatches, where the thread group counts are determined at runtime by data in a GPU buffer. The buffer dependency must be declared with the IndirectArgs flag. `indirectBuffer`: The GPU buffer that contains the indirect dispatch arguments. The buffer dependency must be declared with the IndirectArgs flag. `indirectOffset`: The byte offset within the buffer where the indirect dispatch arguments begin. Must be within the bounds of the buffer. |
| `void ClearBuffer(GpuBuffer buffer, ulong offset = 0, ulong size = ulong.MaxValue)` | Clears a provided buffer by filling it with zeros. The buffer dependency must be declared with the CopyDest flag. |
| `void CopyBufferToBuffer(GpuBuffer source, ulong sourceOffset, GpuBuffer destination, ulong destinationOffset, ulong size)` | Copies a specified region from a source buffer to a destination buffer. The source buffer must be declared with the CopySource flag, and the destination buffer must be declared with the CopyDest flag. |
| `void Barrier()` | Makes everything shaders have written so far visible to the shaders that run after this. Only needed between draws or dispatches in the same pass that touch the same resource, passes are already synchronized through their dependencies. |
| `void Dispose()` |  |

## DepthInfo {#depthinfo}

```csharp
public struct DepthInfo
```

How a pipeline tests and writes depth. The scene has reversed depth, so use [`GpuCompareFunction.Greater`](/nebula/api/graphics-abstractions/#gpucomparefunction) there. The default keeps what is further away.

| Member | Description |
| -- | -- |
| `DepthInfo()` |  |
| `GpuTextureFormat Format` |  |
| `bool DepthWriteEnabled` |  |
| `GpuCompareFunction DepthCompare` |  |
| `bool ClampDepth` | Flattens what is in front of the near plane or behind the far plane onto them, instead of clipping it. |
| `GpuStencilState? Stencil` | Nothing is tested or written without one. It needs a [`DepthInfo.Format`](/nebula/api/graphics-abstractions/#depthinfo) with a stencil. |

## DepthResolveMode {#depthresolvemode}

```csharp
public enum DepthResolveMode
```

How the samples of a multisampled depth texture are combined into one value.

| Value | Description |
| -- | -- |
| `Min` | The smallest depth. This is the closest surface, unless using reversed depth. |
| `Max` | The largest depth. This is the furthest surface, unless using reversed depth. |
| `Average` | The average of all samples. At the edges of objects this is a depth where there is no surface. |

## DescriptorHandle\<T\> {#descriptorhandle-1}

```csharp
public readonly struct DescriptorHandle<T>
```

DescriptorHandles have a one to one relationship with DescriptorHandle{T} in slang. This makes them very convenient to use, at the cost of an extra uint32.

If this handle cost is too high, consider using LiteDescriptorHandle{T} instead, which is just a single uint32.

| Member | Description |
| -- | -- |
| `DescriptorHandle(ulong value)` | DescriptorHandles have a one to one relationship with DescriptorHandle{T} in slang. This makes them very convenient to use, at the cost of an extra uint32. If this handle cost is too high, consider using LiteDescriptorHandle{T} instead, which is just a single uint32. |
| `implicit operator DescriptorHandle<T>(ResourceDescriptor<T> descriptor)` |  |
| `static bool operator Equality(DescriptorHandle<T> left, DescriptorHandle<T> right)` |  |
| `static bool operator Inequality(DescriptorHandle<T> left, DescriptorHandle<T> right)` |  |

## DescriptorType {#descriptortype}

```csharp
public enum DescriptorType
```

How a shader uses a resource.

| Value | Description |
| -- | -- |
| `Constant` |  |
| `ShaderRead` |  |
| `ShaderWrite` |  |

## DispatchArguments {#dispatcharguments}

```csharp
public struct DispatchArguments
```

One dispatch in a buffer for [`ComputePass.DispatchIndirect`](/nebula/api/graphics-abstractions/#computepass), so that the GPU can decide how much work there is. The first number reaches the shader as a constant, the same as for draws.

| Member | Description |
| -- | -- |
| `uint MdiConstant` |  |
| `uint ThreadGroupCountX` |  |
| `uint ThreadGroupCountY` |  |
| `uint ThreadGroupCountZ` |  |

## DrawIndexedArguments {#drawindexedarguments}

```csharp
public struct DrawIndexedArguments
```

One draw in a buffer for [`RenderPass.DrawIndexedInstancedIndirect`](/nebula/api/graphics-abstractions/#renderpass), usually written by a compute shader. The layout is the same as `IndirectCommand` in `core.slang`.

| Member | Description |
| -- | -- |
| `uint MdiConstant` | Optional MDI data to be sent along with the draw arguments. |
| `uint IndexCount` | Number of indices to draw. |
| `uint InstanceCount` | Number of instances to draw. |
| `uint FirstIndex` | Offset into the index buffer (in elements). |
| `int BaseVertex` | Added to each index before fetching a vertex. |
| `uint FirstInstance` | First instance to draw. Only per instance vertex buffers use it, SV\_InstanceID always starts at 0. |

## GpuAlphaMode {#gpualphamode}

```csharp
public enum GpuAlphaMode
```

Whether the desktop is visible through a window where its alpha is low. Our windows are always [`GpuAlphaMode.Opaque`](/nebula/api/graphics-abstractions/#gpualphamode).

| Value | Description |
| -- | -- |
| `Unspecified` | Indicates that the transparency behavior is not specified. |
| `Opaque` | Indicates to ignore the transparency behavior. |
| `Premultiplied` | Indicates that the transparency behavior is premultiplied. Each color is first scaled by the alpha value. The alpha value itself is the same in both straight and premultiplied alpha. Typically, no color channel value is greater than the alpha channel value. If a color channel value in a premultiplied format is greater than the alpha channel, the standard source-over blending math results in an additive blend. |
| `Unpremultiplied` | Indicates that the transparency behavior is not premultiplied. The alpha channel indicates the transparency of the color. |

## GpuBlendComponent {#gpublendcomponent}

```csharp
public struct GpuBlendComponent
```

One half of a [`GpuBlendState`](/nebula/api/graphics-abstractions/#gpublendstate). It multiplies the new and the old value by their factors and combines them with the operation.

| Member | Description |
| -- | -- |
| `GpuBlendComponent()` |  |
| `GpuBlendOperation Operation` |  |
| `GpuBlendFactor SourceFactor` |  |
| `GpuBlendFactor DestinationFactor` |  |
| `static GpuBlendComponent Replace { get; }` | Default blending state that replaces destination with the source. |
| `static GpuBlendComponent Over { get; }` | Blend state of (1 \* src) + ((1 - src\_alpha) \* dst). |

## GpuBlendFactor {#gpublendfactor}

```csharp
public enum GpuBlendFactor
```

What a side of the blend is multiplied by. Src is the output of the shader and Dst is what is in the texture. Src1 is a second output of the same shader, and Constant is set with [`RenderPass.SetBlendConstant`](/nebula/api/graphics-abstractions/#renderpass).

| Value | Description |
| -- | -- |
| `Zero` |  |
| `One` |  |
| `Src` |  |
| `OneMinusSrc` |  |
| `SrcAlpha` |  |
| `OneMinusSrcAlpha` |  |
| `Dst` |  |
| `OneMinusDst` |  |
| `DstAlpha` |  |
| `OneMinusDstAlpha` |  |
| `SrcAlphaSaturated` |  |
| `Constant` |  |
| `OneMinusConstant` |  |
| `Src1` |  |
| `OneMinusSrc1` |  |
| `Src1Alpha` |  |
| `OneMinusSrc1Alpha` |  |

## GpuBlendOperation {#gpublendoperation}

```csharp
public enum GpuBlendOperation
```

How both sides of a blend are put together, once they are multiplied by their factors. [`GpuBlendOperation.Min`](/nebula/api/graphics-abstractions/#gpublendoperation) and [`GpuBlendOperation.Max`](/nebula/api/graphics-abstractions/#gpublendoperation) ignore the factors.

| Value | Description |
| -- | -- |
| `Add` |  |
| `Subtract` |  |
| `ReverseSubtract` |  |
| `Min` |  |
| `Max` |  |

## GpuBlendState {#gpublendstate}

```csharp
public struct GpuBlendState
```

How the output of a shader is combined with what is already in the texture. Colors in the scene are premultiplied, so [`GpuBlendState.PremultipliedAlphaBlending`](/nebula/api/graphics-abstractions/#gpublendstate) is the one to start with.

| Member | Description |
| -- | -- |
| `GpuBlendState()` |  |
| `GpuBlendComponent Color` |  |
| `GpuBlendComponent Alpha` |  |
| `static GpuBlendState Replace { get; }` | Blend mode that does no color blending, just overwrites the output with the contents of the shader. |
| `static GpuBlendState AlphaBlending { get; }` | Blend mode that does standard alpha blending with non-premultiplied alpha. |
| `static GpuBlendState PremultipliedAlphaBlending { get; }` | Blend mode that does standard alpha blending with premultiplied alpha. |
| `static GpuBlendState Additive { get; }` | Used for glowing effects (fire, lasers, light sources). It simply sums the colors. |
| `static GpuBlendState Multiply { get; }` | Used for shadows, stains, or darkening effects. |

## GpuBuffer {#gpubuffer}

```csharp
public abstract class GpuBuffer : GpuResource
```

Memory on the GPU, for anything that is not an image.

| Member | Description |
| -- | -- |
| `ReadOnlySpan<byte> Label { get; }` | Gets the name for debugging, in UTF-8. |
| `GpuHeapType HeapType { get; }` | Gets where the memory of this buffer is. |
| `GpuBufferUsage Usage { get; }` | What usage this buffer is allowed. |
| `uint ElementCount { get; }` | Gets the number of elements in this buffer. Will equal SizeInBytes if ElementSize is 1. |
| `uint Stride { get; }` | Gets the stride (individual element size) of this buffer in bytes. For byte-address buffers, this will be 1. |
| `uint TotalSizeInBytes { get; }` | Gets the size of this buffer in bytes. |
| `virtual uint MemoryInBytes { get; }` | Gets how much memory this buffer has, which is less than its size if it's sparse. |
| `uint? FreeInBytes { get; }` | Gets how much of this buffer is free, if it's shared by many allocations. Otherwise null. |
| `uint Alignment { get; }` | Gets the alignment of this buffer. |
| `abstract ResourceDescriptor<GpuBuffer> GetDescriptorIndex(DescriptorType type)` | Gets the index shaders use to access this buffer. Throws if the buffer wasn't created with a usage allowing it. |
| `bool TryFormat(Span<char> destination, out int charsWritten, ReadOnlySpan<char> format, IFormatProvider? provider)` |  |

## GpuBufferInfo {#gpubufferinfo}

```csharp
public ref struct GpuBufferInfo
```

What to create a [`GpuBuffer`](/nebula/api/graphics-abstractions/#gpubuffer) with. A buffer can't grow later on, so for one with an unknown size make it large and set [`GpuBufferInfo.IsSparse`](/nebula/api/graphics-abstractions/#gpubufferinfo).

| Member | Description |
| -- | -- |
| `GpuBufferInfo()` |  |
| `GpuBufferUsage Usage` |  |
| `ReadOnlySpan<byte> Label` |  |
| `uint ElementCount` |  |
| `uint Stride` |  |
| `GpuHeapType HeapType` |  |
| `bool IsSparse` | Creates it without any memory, for large buffers that are rarely full. Use [`IGraphicsContext.EnsureBufferMemory`](/nebula/api/graphics-abstractions/#igraphicscontext) before a part of it is read or written. |
| `uint TotalSizeInBytes { get; }` | Total size of the buffer in bytes. Throws if this doesn't fit, rather than wrapping to a buffer that is too small. |

## GpuBufferUsage {#gpubufferusage}

```csharp
public enum GpuBufferUsage : uint
```

What a buffer can be used for, which decides its alignment and how shaders can access it. Shaders need [`GpuBufferUsage.Storage`](/nebula/api/graphics-abstractions/#gpubufferusage) to read or write it, or [`GpuBufferUsage.Uniform`](/nebula/api/graphics-abstractions/#gpubufferusage) for a constant buffer. Every buffer can be copied, with or without the copy flags.

| Value | Description |
| -- | -- |
| `None` |  |
| `Vertex` |  |
| `Index` |  |
| `Uniform` |  |
| `Storage` |  |
| `Indirect` |  |
| `CopyDst` |  |
| `CopySrc` |  |

## GpuBufferWriteType {#gpubufferwritetype}

```csharp
public enum GpuBufferWriteType
```

How data gets from the CPU to a buffer. [`GpuBufferWriteType.Auto`](/nebula/api/graphics-abstractions/#gpubufferwritetype) uses the ring buffer for constant buffers and anything up to 64 KB, and a staging buffer for the rest.

| Value | Description |
| -- | -- |
| `Auto` | Let nebula determine the best way to write the buffer. |
| `StagingBuffer` | Data is written to a CPU staging buffer, then copied over to the GPU at start of frame. Each write creates a new staging buffer. |
| `RingBuffer` | Data is written to a CPU ring buffer, then copied over to the GPU at the start of each frame. The ring buffer is persistently mapped. |
| `Direct` | Data is written directly to the GPU buffer if Resize-BAR is enabled. |

## GpuColorTarget {#gpucolortarget}

```csharp
public struct GpuColorTarget
```

A texture that a pass draws colors to. It has to be created with [`GpuTextureUsage.RenderAttachment`](/nebula/api/graphics-abstractions/#gputextureusage).

| Member | Description |
| -- | -- |
| `GpuColorTarget()` |  |
| `GpuTexture Texture` |  |
| `GpuTexture? ResolveTarget` | If Texture is multisampled, the target to resolve to after the pass completes. |
| `LoadOp LoadOp` |  |
| `StoreOp StoreOp` |  |
| `Vector4 ClearColor` |  |

## GpuColorWrites {#gpucolorwrites}

```csharp
public enum GpuColorWrites : byte
```

Which channels of a texture a pipeline changes, the others keep what is in them.

| Value | Description |
| -- | -- |
| `None` |  |
| `Red` |  |
| `Green` |  |
| `Blue` |  |
| `Alpha` |  |
| `All` |  |

## GpuCompareFunction {#gpucomparefunction}

```csharp
public enum GpuCompareFunction
```

When a pixel passes the depth test, with its own depth on the left. [`GpuCompareFunction.Greater`](/nebula/api/graphics-abstractions/#gpucomparefunction) keeps what is closer to the camera in the scene, as depth is reversed there.

| Value | Description |
| -- | -- |
| `Never` |  |
| `Less` |  |
| `Equal` |  |
| `LessEqual` |  |
| `Greater` |  |
| `NotEqual` |  |
| `GreaterEqual` |  |
| `Always` |  |

## GpuComputePassInfo {#gpucomputepassinfo}

```csharp
public ref struct GpuComputePassInfo
```

The name of a compute pass and every resource it touches. The dependencies are what the GPU waits for before the pass starts. A buffer that shaders only reach through a handle has to be in there too, and nothing warns you if it's missing.

| Member | Description |
| -- | -- |
| `GpuComputePassInfo()` |  |
| `ReadOnlySpan<byte> Label` |  |
| `ReadOnlySpan<GpuDependency> Dependencies` |  |

## GpuComputePipeline {#gpucomputepipeline}

```csharp
public abstract class GpuComputePipeline : GpuResource
```

A compiled compute shader. Use a [`SlangComputePipeline`](/nebula/api/rendering/#slangcomputepipeline) to get one that is compiled again when its file changes.

## GpuComputePipelineInfo {#gpucomputepipelineinfo}

```csharp
public ref struct GpuComputePipelineInfo
```

What to create a [`GpuComputePipeline`](/nebula/api/graphics-abstractions/#gpucomputepipeline) with. The shader module isn't needed anymore once that is done.

| Member | Description |
| -- | -- |
| `GpuComputePipelineInfo()` |  |
| `ReadOnlySpan<byte> Label` |  |
| `GpuShaderModule Shader` |  |

## GpuCullMode {#gpucullmode}

```csharp
public enum GpuCullMode
```

Which side of triangles is left out. [`GpuFrontFace`](/nebula/api/graphics-abstractions/#gpufrontface) decides what the front is.

| Value | Description |
| -- | -- |
| `None` |  |
| `Front` |  |
| `Back` |  |

## GpuDependency {#gpudependency}

```csharp
public struct GpuDependency
```

What a pass reads or writes. The engine makes sure that whatever wrote to it before is done.

| Member | Description |
| -- | -- |
| `GpuDependency()` |  |
| `GpuResource Resource` |  |
| `GpuUsage Usage` |  |
| `static GpuDependency Read(GpuTexture texture, GpuUsage usage = GpuUsage.ShaderRead)` |  |
| `static GpuDependency Write(GpuTexture texture, GpuUsage usage = GpuUsage.ShaderWrite)` |  |
| `static GpuDependency Read<T>(UniformBuffer<T> buffer, GpuUsage usage = GpuUsage.ShaderRead)` |  |
| `static GpuDependency Read(GpuBufferHeap buffer, GpuUsage usage = GpuUsage.ShaderRead)` |  |
| `static GpuDependency Read(GpuBuffer buffer, GpuUsage usage = GpuUsage.ShaderRead)` |  |
| `static GpuDependency Write<T>(UniformBuffer<T> buffer, GpuUsage usage = GpuUsage.ShaderWrite)` |  |
| `static GpuDependency Write(GpuBufferHeap buffer, GpuUsage usage = GpuUsage.ShaderWrite)` |  |
| `static GpuDependency Write(GpuBuffer buffer, GpuUsage usage = GpuUsage.ShaderWrite)` |  |

## GpuDepthTarget {#gpudepthtarget}

```csharp
public struct GpuDepthTarget
```

The texture with the depth of a pass. When it's read only, objects are still hidden behind others but don't write their own depth, and it can't be cleared. To read the depth in a shader at the same time, the stencil has to be read only as well.

| Member | Description |
| -- | -- |
| `GpuDepthTarget()` |  |
| `GpuTexture Texture` |  |
| `ushort Layer` | The layer of a texture array to draw to, the others are left as they are. |
| `GpuTexture? ResolveTarget` | The target to resolve to after the pass completes, with the same format. If Texture isn't multisampled, it's copied. A stencil with multiple samples isn't resolved. |
| `DepthResolveMode ResolveMode` | How to combine samples when resolving. Falls back to [`DepthResolveMode.Average`](/nebula/api/graphics-abstractions/#depthresolvemode) on hardware that doesn't support the others. |
| `LoadOp DepthLoadOp` |  |
| `StoreOp DepthStoreOp` |  |
| `float DepthClearValue` |  |
| `bool DepthReadOnly` |  |
| `LoadOp StencilLoadOp` |  |
| `StoreOp StencilStoreOp` |  |
| `byte StencilClearValue` |  |
| `bool StencilReadOnly` | Keeps the stencil as it is, pipelines can still test it. Turn this off to write or clear it. |

## GpuExtent3D {#gpuextent3d}

```csharp
public struct GpuExtent3D
```

The size of a texture or of a part of it, in pixels. The last number is the depth of a 3D texture, and how many layers there are for all others.

| Member | Description |
| -- | -- |
| `GpuExtent3D()` |  |
| `GpuExtent3D(uint width, uint height, ushort depthOrArrayLayers = 1)` |  |
| `GpuExtent3D(int width, int height, int depthOrArrayLayers = 1)` |  |
| `uint Width` |  |
| `uint Height` |  |
| `ushort DepthOrArrayLayers` |  |

## GpuFrontFace {#gpufrontface}

```csharp
public enum GpuFrontFace
```

Which side of a triangle is the front, from the order of its corners on the screen. All meshes of the engine are counter clockwise.

| Value | Description |
| -- | -- |
| `CCW` | Triangles with vertices in counter clockwise order are considered the front face. This is the default with right handed coordinate spaces. |
| `CW` | Triangles with vertices in clockwise order are considered the front face. This is the default with left handed coordinate spaces. |

## GpuHeapType {#gpuheaptype}

```csharp
public enum GpuHeapType
```

Which memory a buffer is in. Data for a buffer on the GPU goes through one on the CPU first, which [`IGraphicsContext.WriteBuffer`](/nebula/api/graphics-abstractions/#igraphicscontext) does for you.

| Value | Description |
| -- | -- |
| `Gpu` | GpuBuffer is created within GPU memory. This is the most common type of buffer and is ideal for buffers that are frequently read from by the GPU, such as vertex buffers, index buffers, and constant buffers. |
| `Cpu` | GpuBuffer is created within CPU memory. This type of buffer is ideal for buffers that are frequently updated by the CPU, such as staging buffers for data uploads. |

## GpuImageCopyView {#gpuimagecopyview}

```csharp
public struct GpuImageCopyView
```

Where in a texture [`IGraphicsContext.WriteTexture`](/nebula/api/graphics-abstractions/#igraphicscontext) starts to write. Z of the origin is the layer.

| Member | Description |
| -- | -- |
| `GpuTexture Texture` |  |
| `uint MipLevel` |  |
| `Vector3ui Origin` |  |

## GpuIndexFormat {#gpuindexformat}

```csharp
public enum GpuIndexFormat
```

The size of each index in an index buffer. Meshes always use [`GpuIndexFormat.UInt32`](/nebula/api/graphics-abstractions/#gpuindexformat), as they share one buffer.

| Value | Description |
| -- | -- |
| `UInt16` |  |
| `UInt32` |  |

## GpuPassTime {#gpupasstime}

```csharp
public readonly record struct GpuPassTime
```

How long the GPU took for the passes with this label in one frame.

| Member | Description |
| -- | -- |
| `GpuPassTime(string Label, double Milliseconds)` | How long the GPU took for the passes with this label in one frame. |
| `string Label { get; init; }` |  |
| `double Milliseconds { get; init; }` |  |

## GpuPolygonMode {#gpupolygonmode}

```csharp
public enum GpuPolygonMode
```

Whether triangles are filled or only have their edges drawn. For a wireframe of the whole scene, set [`NebulaEngine.IsWireframe`](/nebula/api/nebula/#nebulaengine) instead.

| Value | Description |
| -- | -- |
| `Fill` |  |
| `Line` |  |

## GpuPrimitiveTopology {#gpuprimitivetopology}

```csharp
public enum GpuPrimitiveTopology
```

The shapes that a draw makes out of its vertices. Lines are always a pixel wide, and Metal can't draw [`GpuPrimitiveTopology.Patch`](/nebula/api/graphics-abstractions/#gpuprimitivetopology).

| Value | Description |
| -- | -- |
| `Point` |  |
| `Line` |  |
| `Triangle` |  |
| `Patch` |  |

## GpuRenderPassInfo {#gpurenderpassinfo}

```csharp
public ref struct GpuRenderPassInfo
```

What a pass draws to, and every other resource it touches. The dependencies are what the GPU waits for before the pass starts. A texture that shaders only reach through a handle has to be in there too, and nothing warns you if it's missing.

| Member | Description |
| -- | -- |
| `GpuRenderPassInfo()` |  |
| `ReadOnlySpan<byte> Label` |  |
| `GpuDepthTarget? DepthTarget` |  |
| `ReadOnlySpan<GpuColorTarget> ColorTargets` |  |
| `ReadOnlySpan<GpuDependency> Dependencies` |  |

## GpuRenderPipeline {#gpurenderpipeline}

```csharp
public abstract class GpuRenderPipeline : GpuResource
```

The shaders of a draw with all of its settings, compiled together. Use a [`SlangRenderPipeline`](/nebula/api/rendering/#slangrenderpipeline) to get one that is compiled again when its shader changes.

## GpuRenderPipelineInfo {#gpurenderpipelineinfo}

```csharp
public ref struct GpuRenderPipelineInfo
```

What to create a [`GpuRenderPipeline`](/nebula/api/graphics-abstractions/#gpurenderpipeline) with. The formats and the sample count have to match the pass it's used in. Leave out the fragment shader to only write depth.

| Member | Description |
| -- | -- |
| `GpuRenderPipelineInfo()` |  |
| `ReadOnlySpan<byte> Label` |  |
| `ReadOnlySpan<VertexLayoutInfo> VertexInfo` |  |
| `GpuShaderModule VertexShader` |  |
| `GpuShaderModule? FragmentShader` |  |
| `GpuPrimitiveTopology Topology` |  |
| `uint SampleCount` |  |
| `GpuCullMode CullMode` |  |
| `GpuFrontFace FrontFace` |  |
| `GpuPolygonMode PolygonMode` |  |
| `ReadOnlySpan<ColorInfo> ColorTargets` |  |
| `DepthInfo? DepthTarget` |  |

## GpuResource {#gpuresource}

```csharp
public abstract class GpuResource
```

Something that lives on the GPU. What backs it is up to the graphics backend, and isn't visible from here.

| Member | Description |
| -- | -- |
| `bool IsValid { get; protected set; }` |  |
| `abstract void Dispose(bool immediately)` |  |
| `void Dispose()` |  |

## GpuSampler {#gpusampler}

```csharp
public abstract class GpuSampler : GpuResource
```

How shaders read a texture between its texels and past its edges. The engine already has one of each [`SamplerType`](/nebula/api/graphics/#samplertype), which shaders use by name, so there is rarely a reason to create another.

| Member | Description |
| -- | -- |
| `abstract ResourceDescriptor<GpuSampler> GetDescriptorIndex()` | Gets the index shaders use to access this sampler. |

## GpuShaderModule {#gpushadermodule}

```csharp
public abstract class GpuShaderModule : GpuResource
```

One entry point of a shader file, compiled for the GPU API in use. It's only needed until the pipeline is created.

## GpuStencilOperation {#gpustenciloperation}

```csharp
public enum GpuStencilOperation
```

What happens to the stencil of a pixel. Reference is the number set with [`RenderPass.SetStencilReference`](/nebula/api/graphics-abstractions/#renderpass).

| Value | Description |
| -- | -- |
| `Keep` |  |
| `Zero` |  |
| `Replace` | Writes the reference. |
| `IncrementClamp` | Adds 1, and stays at 255. |
| `DecrementClamp` | Subtracts 1, and stays at 0. |
| `Invert` |  |
| `IncrementWrap` | Adds 1, and goes from 255 to 0. |
| `DecrementWrap` | Subtracts 1, and goes from 0 to 255. |

## GpuStencilState {#gpustencilstate}

```csharp
public struct GpuStencilState
```

How a pipeline tests and writes the stencil. One pipeline can mark pixels with [`GpuStencilOperation.Replace`](/nebula/api/graphics-abstractions/#gpustenciloperation), and another only draws there with [`GpuCompareFunction.Equal`](/nebula/api/graphics-abstractions/#gpucomparefunction). The default draws everywhere and leaves the stencil as it is.

This is the same for both sides of a triangle. Use two pipelines with a different [`GpuCullMode`](/nebula/api/graphics-abstractions/#gpucullmode) to tell them apart.

| Member | Description |
| -- | -- |
| `GpuStencilState()` |  |
| `GpuCompareFunction Compare` | When a pixel passes the test, with the reference on the left and the stencil on the right. |
| `GpuStencilOperation PassOperation` | For pixels that pass both the stencil and the depth test. |
| `GpuStencilOperation FailOperation` | For pixels that don't pass the stencil test. |
| `GpuStencilOperation DepthFailOperation` | For pixels that pass the stencil test, but are behind something. |
| `byte ReadMask` | The bits that are compared, of both the reference and the stencil. |
| `byte WriteMask` | The bits that can be written, the others keep their value. |

## GpuTexture {#gputexture}

```csharp
public abstract class GpuTexture : GpuResource, IAsset
```

An image on the GPU.

| Member | Description |
| -- | -- |
| `static Handle<GpuTexture> Default { get; }` |  |
| `static Handle<GpuTexture> Missing { get; }` |  |
| `static Handle<GpuTexture> BlankDiffuse { get; }` |  |
| `static Handle<GpuTexture> BlankNormal { get; }` |  |
| `string Label { get; }` | Gets the readable label for this asset. |
| `GpuTextureUsage Usage { get; }` |  |
| `GpuTextureFormat Format { get; }` |  |
| `GpuTextureDimension Dimension { get; }` |  |
| `uint Width { get; }` |  |
| `uint Height { get; }` |  |
| `ushort DepthOrArrayLayers { get; }` |  |
| `ushort MipLevelCount { get; }` |  |
| `ushort SampleCount { get; }` |  |
| `abstract ulong ImTextureID { get; }` | Used to draw this texture with ImGui. |
| `abstract ResourceDescriptor<GpuTexture> GetDescriptorIndex(DescriptorType type)` | Gets the index shaders use to access this texture. Throws if the texture wasn't created with a usage allowing it. |

## GpuTextureDimension {#gputexturedimension}

```csharp
public enum GpuTextureDimension
```

The shape of a texture. A cube has six layers, one for each side. Mips can't be generated for 1D and 3D textures.

| Value | Description |
| -- | -- |
| `_1D` |  |
| `_2D` |  |
| `_2DArray` |  |
| `Cube` |  |
| `CubeArray` |  |
| `_3D` |  |

## GpuTextureFormat {#gputextureformat}

```csharp
public enum GpuTextureFormat
```

How a pixel is stored. Use an sRGB format for images with colors, shaders then read linear values. Everything else, such as normals or roughness, needs one without.

| Value | Description |
| -- | -- |
| `Undefined` |  |
| `RGBA8UnormSrgb` |  |
| `RGBA8Unorm` |  |
| `RGBA16Float` |  |
| `Depth32Float` |  |
| `R32Float` |  |
| `R16Float` |  |
| `BC7UnormSrgb` | Compressed colors with a byte per pixel. Shaders read them like any other, but nothing can be drawn to them. The size of the texture must be a multiple of 4. |
| `BC7Unorm` | Compressed colors with a byte per pixel. Shaders read them like any other, but nothing can be drawn to them. The size of the texture must be a multiple of 4. |
| `Depth32FloatStencil8` | Depth together with a stencil, which is a number from 0 to 255 for each pixel. It needs up to twice the memory of [`GpuTextureFormat.Depth32Float`](/nebula/api/graphics-abstractions/#gputextureformat). Shaders can only read the depth. |

## GpuTextureInfo {#gputextureinfo}

```csharp
public ref struct GpuTextureInfo
```

What to create a [`GpuTexture`](/nebula/api/graphics-abstractions/#gputexture) with. Set the clear values to what a pass will clear it to, as Direct3D is faster if it knows them from the start.

| Member | Description |
| -- | -- |
| `GpuTextureInfo()` |  |
| `ReadOnlySpan<byte> Label` | Debug label of the texture. This will show up in graphics debuggers for easy identification. |
| `GpuTextureUsage Usage` | Allowed usages of the texture. |
| `GpuTextureFormat Format` | Format of the texture. |
| `GpuTextureDimension Dimension` | Dimensions of the texture. |
| `ushort MipLevelCount` | Mip count of texture. For a texture with no extra mips, this must be 1. |
| `ushort SampleCount` | Sample count of texture. |
| `GpuExtent3D Size` |  |
| `Vector4? ClearColor` |  |
| `float? ClearDepth` |  |
| `byte? ClearStencil` |  |

## GpuTextureLayout {#gputexturelayout}

```csharp
public struct GpuTextureLayout
```

How pixels are stored. For compressed formats, a row has the blocks of 4 rows of pixels.

| Member | Description |
| -- | -- |
| `GpuTextureLayout()` |  |
| `uint Offset` |  |
| `uint BytesPerRow` |  |
| `uint RowsPerImage` |  |

## GpuTextureReadback {#gputexturereadback}

```csharp
public abstract class GpuTextureReadback
```

A copy of a texture on its way back from the GPU, made by [`IGraphicsContext.ReadTexture`](/nebula/api/graphics-abstractions/#igraphicscontext).

| Member | Description |
| -- | -- |
| `protected GpuTextureReadback(uint width, uint height, GpuTextureFormat format)` | A copy of a texture on its way back from the GPU, made by [`IGraphicsContext.ReadTexture`](/nebula/api/graphics-abstractions/#igraphicscontext). |
| `uint Width { get; }` |  |
| `uint Height { get; }` |  |
| `GpuTextureFormat Format { get; }` |  |
| `abstract byte[] Read()` | Waits for the GPU to finish the copy. The frame it was made in must have ended. Returns: The pixels in the format of the texture, row after row without padding. |
| `abstract void Dispose()` |  |

## GpuTextureUsage {#gputextureusage}

```csharp
public enum GpuTextureUsage : uint
```

What a texture can be used for. [`GpuTextureUsage.TextureBinding`](/nebula/api/graphics-abstractions/#gputextureusage) is for reading it in shaders, [`GpuTextureUsage.StorageBinding`](/nebula/api/graphics-abstractions/#gputextureusage) for writing to it from them and [`GpuTextureUsage.RenderAttachment`](/nebula/api/graphics-abstractions/#gputextureusage) for drawing to it. Every texture can be copied, with or without the copy flags.

| Value | Description |
| -- | -- |
| `None` |  |
| `CopySrc` |  |
| `CopyDst` |  |
| `TextureBinding` |  |
| `StorageBinding` |  |
| `RenderAttachment` |  |
| `GenerateMips` | Allows [`IGraphicsContext.GenerateMips`](/nebula/api/graphics-abstractions/#igraphicscontext) to be called on this texture. Internally this enables unordered access on the resource (and makes sRGB resources typeless so a UNORM UAV can alias them). |

## GpuUsage {#gpuusage}

```csharp
public enum GpuUsage
```

What a pass does with a resource.

| Value | Description |
| -- | -- |
| `None` |  |
| `ShaderRead` |  |
| `IndirectArgs` |  |
| `ConstantBuffer` |  |
| `IndexBuffer` |  |
| `VertexBuffer` |  |
| `CopySource` |  |
| `ShaderWrite` |  |
| `CopyDest` |  |

## GpuVertexFormat {#gpuvertexformat}

```csharp
public enum GpuVertexFormat
```

The type of a [`VertexAttribute`](/nebula/api/graphics-abstractions/#vertexattribute). Norm formats store whole numbers that the shader reads as 0 to 1, or -1 to 1 if they are signed.

| Value | Description |
| -- | -- |
| `Uint8` |  |
| `Uint8x2` |  |
| `Uint8x4` |  |
| `Sint8` |  |
| `Sint8x2` |  |
| `Sint8x4` |  |
| `Unorm8` |  |
| `Unorm8x2` |  |
| `Unorm8x4` |  |
| `Snorm8` |  |
| `Snorm8x2` |  |
| `Snorm8x4` |  |
| `Uint16` |  |
| `Uint16x2` |  |
| `Uint16x4` |  |
| `Sint16` |  |
| `Sint16x2` |  |
| `Sint16x4` |  |
| `Unorm16` |  |
| `Unorm16x2` |  |
| `Unorm16x4` |  |
| `Snorm16` |  |
| `Snorm16x2` |  |
| `Snorm16x4` |  |
| `Float16` |  |
| `Float16x2` |  |
| `Float16x4` |  |
| `Float32` |  |
| `Float32x2` |  |
| `Float32x3` |  |
| `Float32x4` |  |
| `Uint32` |  |
| `Uint32x2` |  |
| `Uint32x3` |  |
| `Uint32x4` |  |
| `Sint32` |  |
| `Sint32x2` |  |
| `Sint32x3` |  |
| `Sint32x4` |  |
| `Unorm10_10_10_2` |  |
| `Unorm8x4BGRA` |  |

## GpuVertexStepMode {#gpuvertexstepmode}

```csharp
public enum GpuVertexStepMode
```

Whether a vertex buffer moves on with each vertex or with each instance. The engine uses the latter for the draw ids.

| Value | Description |
| -- | -- |
| `Vertex` |  |
| `Instance` |  |

## GraphicsContextExtensions {#graphicscontextextensions}

```csharp
public static class GraphicsContextExtensions
```

Creates and fills resources from typed data. These work out the sizes in bytes that [`IGraphicsContext`](/nebula/api/graphics-abstractions/#igraphicscontext) itself needs.

| Member | Description |
| -- | -- |
| `GpuBuffer CreateBuffer<T>(this IGraphicsContext context, ReadOnlySpan<byte> Label, uint elementCount, GpuBufferUsage usage)` | Creates a new uninitialized GPU buffer of the specified type and element count. |
| `GpuBuffer CreateBuffer<T>(this IGraphicsContext context, ReadOnlySpan<byte> Label, ReadOnlySpan<T> data, GpuBufferUsage usage)` | Creates a new GPU buffer of the specified type and fills it with data. |
| `void WriteBuffer<T>(this IGraphicsContext context, GpuBuffer buffer, ReadOnlySpan<T> data, uint elementOffset = 0, GpuBufferWriteType writeType = GpuBufferWriteType.Auto)` |  |
| `GpuTexture CreateTextureFromCheckeredPattern(this IGraphicsContext context, in GpuTextureInfo info, Vector4 color1, Vector4 color2)` | Creates a texture filled with a 4x4 checkerboard of `color1` and `color2`. |
| `GpuTexture CreateTextureFromColor(this IGraphicsContext context, in GpuTextureInfo info, Vector4 color)` | Creates a texture filled with a single color. |
| `GpuTexture CreateTextureFromPixels<T>(this IGraphicsContext context, in GpuTextureInfo info, ReadOnlySpan<T> pixels)` | Creates a texture from tightly packed pixel data for mip 0 of every array layer (layer after layer, row after row). The pixel data must already be in the texture's format. If the texture has more than one mip level, the remaining levels are generated on the GPU. |
| `void WritePixels<T>(this IGraphicsContext context, GpuTexture texture, ReadOnlySpan<T> pixels)` | Replaces everything in a 2D texture without mips, such as for one that is drawn on the CPU. The pixel data is tightly packed and must already be in the texture's format. |
| `GpuTexture CreateTextureFromMips(this IGraphicsContext context, in GpuTextureInfo info, ReadOnlySpan<byte> pixels)` | Creates a 2D texture from tightly packed pixel data for all of its mip levels, from the largest to the smallest. |

## IGraphicsContext {#igraphicscontext}

```csharp
public interface IGraphicsContext
```

The GPU. Creates resources and starts passes, in the same way on all platforms.

| Member | Description |
| -- | -- |
| `bool IsRayTracingSupported { get; }` |  |
| `bool IsIntegrated { get; }` | If the GPU is a part of the processor and uses the same memory, which makes it a lot slower than others. The ones of Apple are fast enough to not count as one. |
| `ShaderMode ShaderMode { get; }` | Gets where shaders come from. |
| `ReadOnlySpan<GpuPassTime> PassTimes { get; }` | How long the GPU took for each pass in the order they ran, the first is the whole frame. These are a few frames old, as the GPU has to finish them first, and empty until it has. Passes with the same label are added up. |
| `GpuShaderModule LoadShaderModule(ShaderTarget target, string path, ReadOnlySpan<byte> entryPoint, IDictionary<string, string> macros)` | Loads a shader. With [`ShaderMode.Cooked`](/nebula/api/graphics-abstractions/#shadermode) the file doesn't have to exist. |
| `GpuBuffer CreateBuffer(in GpuBufferInfo info)` |  |
| `void EnsureBufferMemory(GpuBuffer buffer, uint byteOffset, uint size)` | Gives a part of a sparse buffer the memory it needs. It keeps this until it's disposed, and what is in it is undefined until something is written to it. Does nothing for other buffers. |
| `void WriteBuffer(GpuBuffer buffer, ReadOnlySpan<byte> data, ulong byteOffset = 0, GpuBufferWriteType writeType = GpuBufferWriteType.Auto)` |  |
| `void ClearBuffer(GpuBuffer buffer, ulong byteOffset = 0, ulong size = ulong.MaxValue)` | Clears a buffer. Note: This will clear at the start of frame, if you wish to clear inline (e.g. between passes), call Clear within GpuComputePass or GpuRenderPass. |
| `GpuComputePipeline CreateComputePipeline(in GpuComputePipelineInfo info)` |  |
| `GpuRenderPipeline CreateRenderPipeline(in GpuRenderPipelineInfo info)` |  |
| `GpuSampler CreateSampler(SamplerType type)` |  |
| `GpuSampler CreateSampler(ComparisonSamplerType type)` |  |
| `GpuTexture CreateTexture(in GpuTextureInfo info)` |  |
| `void WriteTexture(GpuImageCopyView destination, GpuExtent3D size, GpuTextureLayout layout, ReadOnlySpan<byte> data)` |  |
| `void GenerateMips(GpuTexture texture)` | Generates mip levels 1..N of every array layer on the GPU by downsampling mip 0. The texture must have been created with [`GpuTextureUsage.GenerateMips`](/nebula/api/graphics-abstractions/#gputextureusage). This is queued alongside pending writes, so call it after [`IGraphicsContext.WriteTexture`](/nebula/api/graphics-abstractions/#igraphicscontext) has been used to fill mip 0. |
| `GpuTextureReadback ReadTexture(GpuTexture texture, uint mipLevel = 0)` | Copies a mip level of a color texture so it can be read, as it is at this point in the frame. This can also be the surface texture. Call it between passes, and read the result after [`IGraphicsContext.EndFrame`](/nebula/api/graphics-abstractions/#igraphicscontext). |
| `RenderPass BeginRenderPass(in GpuRenderPassInfo info)` |  |
| `ComputePass BeginComputePass(in GpuComputePassInfo info)` |  |

## IPass {#ipass}

```csharp
public interface IPass
```

What render and compute passes have in common. Both are ref structs and can't be converted to an interface, so use it as a constraint with `where T : IPass, allows ref struct`.

| Member | Description |
| -- | -- |
| `void SetConstants(ReadOnlySpan<byte> data, uint offset = 0)` |  |
| `void SetConstants<T>(ReadOnlySpan<T> data, uint elementOffset = 0)` |  |
| `void SetConstant<T>(ref T data)` |  |
| `void SetConstantBuffer(uint index, GpuBuffer buffer)` | Sets the constant buffer at the specified index to the provided GPU buffer. Ensure that the specified GPU buffer is valid and bound before calling this method. An exception may be thrown if the index is out of range or if the buffer is not compatible with the shader stage. `index`: The zero-based index of the constant buffer to set. Must be within the valid range of available constant buffer slots for the shader stage. `buffer`: The GPU buffer to assign as the constant buffer. This buffer must be properly initialized and compatible with the shader stage that will use it. |
| `void ClearBuffer(GpuBuffer buffer, ulong offset, ulong size)` | Clears a provided buffer by filling it with zeros. The buffer dependency must be declared with the CopyDest flag. |
| `void CopyBufferToBuffer(GpuBuffer source, ulong sourceOffset, GpuBuffer destination, ulong destinationOffset, ulong size)` | Copies a specified region from a source buffer to a destination buffer. The source buffer must be declared with the CopySource flag, and the destination buffer must be declared with the CopyDest flag. |
| `void Barrier()` | Makes everything shaders have written so far visible to the shaders that run after this. Only needed between draws or dispatches in the same pass that touch the same resource, passes are already synchronized through their dependencies. |

## LiteDescriptorHandle\<T\> {#litedescriptorhandle-1}

```csharp
public readonly struct LiteDescriptorHandle<T>
```

Represents a lite alternative to DescriptorHandle{T}. As this is uint32 you must specify uint within slang shaders, and use .view{T} to access the raw resource. This is more error prone as there's no type safety, but it can be more efficient if you are low on space.

| Member | Description |
| -- | -- |
| `LiteDescriptorHandle(uint descriptorIndex)` | Represents a lite alternative to DescriptorHandle{T}. As this is uint32 you must specify uint within slang shaders, and use .view{T} to access the raw resource. This is more error prone as there's no type safety, but it can be more efficient if you are low on space. |
| `readonly uint DescriptorIndex` |  |
| `implicit operator LiteDescriptorHandle<T>(uint index)` |  |
| `implicit operator LiteDescriptorHandle<T>(ResourceDescriptor<T> descriptor)` |  |
| `static bool operator Equality(LiteDescriptorHandle<T> left, LiteDescriptorHandle<T> right)` |  |
| `static bool operator Inequality(LiteDescriptorHandle<T> left, LiteDescriptorHandle<T> right)` |  |

## LoadOp {#loadop}

```csharp
public enum LoadOp
```

What is in a texture at the start of a pass.

| Value | Description |
| -- | -- |
| `Load` |  |
| `Clear` |  |
| `DontCare` |  |

## RenderPass {#renderpass}

```csharp
public readonly ref struct RenderPass : IPass
```

Draws to textures. Dispose it at the end of the pass.

| Member | Description |
| -- | -- |
| `void BindPipeline(GpuRenderPipeline pipeline)` | Binds the specified GPU render pipeline to the command list for rendering operations. This method configures the command list to use the provided pipeline for subsequent draw calls. Ensure that the pipeline is properly initialized before binding. `pipeline`: The GPU render pipeline to bind, which contains the pipeline state and primitive topology settings. |
| `void SetConstants(ReadOnlySpan<byte> data, uint offset = 0)` |  |
| `void SetConstants<T>(ReadOnlySpan<T> data, uint elementOffset = 0)` |  |
| `void SetConstant<T>(ref T data)` |  |
| `void SetConstantBuffer(uint index, GpuBuffer buffer)` | Sets the constant buffer at the specified index to the provided GPU buffer. Ensure that the specified GPU buffer is valid and bound before calling this method. An exception may be thrown if the index is out of range or if the buffer is not compatible with the shader stage. `index`: The zero-based index of the constant buffer to set. Must be within the valid range of available constant buffer slots for the shader stage. `buffer`: The GPU buffer to assign as the constant buffer. This buffer must be properly initialized and compatible with the shader stage that will use it. |
| `void DrawInstanced(uint vertexCount, uint instanceCount, uint firstVertex, uint firstInstance)` | Executes an instanced draw call, rendering multiple instances of geometry in a single operation. Instanced rendering improves performance by reducing the number of draw calls required when rendering multiple copies of the same geometry. Use this method when you need to efficiently render many instances of an object with shared vertex data. `vertexCount`: The number of vertices to render for each instance. `instanceCount`: The total number of instances to render. `firstVertex`: The index of the first vertex to render in each instance. `firstInstance`: The index of the first instance to start rendering from. |
| `void DrawIndexedInstanced(uint indexCount, uint instanceCount, uint firstIndex, int baseVertex, uint firstInstance)` | Executes a draw call that renders multiple indexed instances of a geometry, enabling efficient instanced rendering of repeated objects. Use this method when rendering multiple instances of the same geometry to improve performance and reduce draw calls. Instanced rendering is commonly used for objects such as particles, foliage, or repeated meshes. `indexCount`: The number of indices to use for each instance. Must be greater than zero. `instanceCount`: The number of instances to render. Each instance uses the specified indices. `firstIndex`: The zero-based index of the first index to use from the index buffer. `baseVertex`: The value added to each index before accessing the vertex buffer, allowing for offsetting into different vertex data. `firstInstance`: The zero-based index of the first instance to render. Used for instance-specific data or offsets. |
| `void DrawIndexedInstancedIndirect(GpuBuffer indirectBuffer, ulong indirectOffset, uint count)` | Executes multiple indexed, instanced draw calls using parameters specified in an indirect buffer. Before calling this method, ensure that the indirect buffer is properly populated with the required draw parameters and is in the correct resource state for indirect argument access. The method will assert that the buffer is in the appropriate state. `indirectBuffer`: The GPU buffer containing the indirect draw parameters. The buffer must be in a state that allows indirect argument access. `indirectOffset`: The byte offset within the indirect buffer at which the draw parameters begin. `count`: The number of indexed draw calls to execute, as specified in the indirect buffer. |
| `void DrawIndexedInstancedIndirectMulti(GpuBuffer indirectBuffer, ulong indirectOffset, GpuBuffer countBuffer, ulong countBufferOffset, uint maxCount)` | Executes multiple indexed, instanced draw calls using indirect arguments and a count value sourced from GPU buffers. Both indirectBuffer and countBuffer must be properly initialized and transitioned to the IndirectArgs state before calling this method. The actual number of draw calls executed is determined by the value in countBuffer, up to maxCount. `indirectBuffer`: The GPU buffer containing the indirect draw arguments. Must be in the correct state for indirect argument usage. `indirectOffset`: The byte offset within the indirectBuffer where the draw arguments begin. `countBuffer`: The GPU buffer containing the count of draw calls to execute. Must be in the correct state for indirect argument usage. `countBufferOffset`: The byte offset within the countBuffer where the count value is located. `maxCount`: The maximum number of draw calls to execute. Limits the number of instances drawn, regardless of the value in countBuffer. |
| `void DrawIndexedInstancedIndirectMultiCount(GpuBuffer indirectBuffer, ulong indirectOffset, uint count)` | Executes multiple indexed, instanced draw calls using indirect arguments and a count value. indirectBuffer must be properly initialized and transitioned to the IndirectArgs state before calling this method. `indirectBuffer`: The GPU buffer containing the indirect draw arguments. Must be in the correct state for indirect argument usage. `indirectOffset`: The byte offset within the indirectBuffer where the draw arguments begin. `count`: The number of draw calls to execute. |
| `void SetIndexBuffer(GpuBuffer buffer, GpuIndexFormat indexFormat, ulong offset, ulong size)` |  |
| `void SetVertexBuffer(uint slot, GpuBuffer buffer, ulong offset, ulong size)` |  |
| `void ClearBuffer(GpuBuffer buffer, ulong offset = 0, ulong size = ulong.MaxValue)` | Clears a provided buffer by filling it with zeros. The buffer dependency must be declared with the CopyDest flag. |
| `void CopyBufferToBuffer(GpuBuffer source, ulong sourceOffset, GpuBuffer destination, ulong destinationOffset, ulong size)` | Copies a specified region from a source buffer to a destination buffer. The source buffer must be declared with the CopySource flag, and the destination buffer must be declared with the CopyDest flag. |
| `void SetBlendConstant(Vector4 color)` |  |
| `void SetStencilReference(byte reference)` | Sets the number that the stencil is compared to, and that [`GpuStencilOperation.Replace`](/nebula/api/graphics-abstractions/#gpustenciloperation) writes. It's 0 at the start of a pass. |
| `void SetScissorRect(uint x, uint y, uint width, uint height)` |  |
| `void SetViewport(float x, float y, float width, float height, float minDepth = 0f, float maxDepth = 1f)` |  |
| `void Barrier()` | Makes everything shaders have written so far visible to the shaders that run after this. Only needed between draws or dispatches in the same pass that touch the same resource, passes are already synchronized through their dependencies. |
| `void Dispose()` |  |

## ResourceDescriptor\<T\> {#resourcedescriptor-1}

```csharp
public readonly ref struct ResourceDescriptor<T>
```

How shaders find a resource. This can be stored as either kind of handle, whichever the shader has.

It can only be converted to one, so that it never ends up in a buffer or the constants as it is.

| Member | Description |
| -- | -- |
| `ResourceDescriptor(uint index, ulong value)` | How shaders find a resource. This can be stored as either kind of handle, whichever the shader has. It can only be converted to one, so that it never ends up in a buffer or the constants as it is. `index`: Where it is in the descriptor heap. `value`: What a DescriptorHandle{T} has in a shader. |
| `uint DescriptorIndex { get; }` | Where it is in the descriptor heap. This is what shaders have to call .view{T} on. |
| `implicit operator ResourceDescriptor<T>(uint index)` |  |

## ShaderMode {#shadermode}

```csharp
public enum ShaderMode
```

Where compiled shaders come from. This follows from how the game was started: development builds compile, publishing cooks and published games only read what was cooked.

| Value | Description |
| -- | -- |
| `Compile` | They are compiled from their source files, which can change at any time. |
| `Cook` | The same, but only to save them. Every shader that could be needed has to be loaded once. |
| `Cooked` | They were already compiled while publishing, and there are no source files. |

## ShaderTarget {#shadertarget}

```csharp
public enum ShaderTarget
```

Which stage of a pipeline a shader is for. This has to be the same as in its `[shader("...")]` attribute.

| Value | Description |
| -- | -- |
| `Vertex` |  |
| `Fragment` |  |
| `Compute` |  |

## StoreOp {#storeop}

```csharp
public enum StoreOp
```

What happens to a texture at the end of a pass.

| Value | Description |
| -- | -- |
| `Store` |  |
| `Discard` |  |
| `DontCare` |  |

## TextureFormatExtensions {#textureformatextensions}

```csharp
public static class TextureFormatExtensions
```

Sizes and properties of formats, for working out how much data a texture needs. Compressed formats don't have a size per pixel, use the methods with blocks for code that should work with any.

| Member | Description |
| -- | -- |
| `bool IsDepthFormat(this GpuTextureFormat format)` |  |
| `bool IsStencilFormat(this GpuTextureFormat format)` |  |
| `bool IsSrgbFormat(this GpuTextureFormat format)` |  |
| `bool IsCompressed(this GpuTextureFormat format)` | If pixels are stored together in blocks of 4x4, so that there is no size for a single one. |
| `uint GetBlockCount(this GpuTextureFormat format, uint length)` | Gets the number of blocks for a number of pixels in a row or column. These are the same if it isn't compressed. |
| `uint GetBytesPerBlock(this GpuTextureFormat format)` | Gets the size in bytes of a block, or of a single texel if it isn't compressed. |
| `uint GetBytesPerPixel(this GpuTextureFormat format)` | Gets the size in bytes of a single texel of this format. |

## VertexAttribute {#vertexattribute}

```csharp
public struct VertexAttribute
```

One input of a vertex shader that comes from a vertex buffer. [`VertexAttribute.SemanticName`](/nebula/api/graphics-abstractions/#vertexattribute) is the name after the colon in the shader.

| Member | Description |
| -- | -- |
| `VertexAttribute()` |  |
| `string SemanticName` |  |
| `uint SemanticIndex` |  |
| `GpuVertexFormat Format` |  |
| `uint Offset` |  |

## VertexLayoutInfo {#vertexlayoutinfo}

```csharp
public struct VertexLayoutInfo
```

What is in a vertex buffer. Meshes don't need one, as shaders read their vertices from a global buffer. The pipelines of the engine only use this for the draw ids.

| Member | Description |
| -- | -- |
| `VertexLayoutInfo()` |  |
| `uint ArrayStride` |  |
| `GpuVertexStepMode StepMode` |  |
| `VertexAttribute[] Attributes` |  |
