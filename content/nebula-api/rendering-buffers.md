+++
title = 'Nebula.Rendering.Buffers'
url = '/nebula/api/rendering-buffers/'
summary = '''[`EmitterShape`](/nebula/api/rendering-buffers/#emittershape), [`GlobalBuffers`](/nebula/api/rendering-buffers/#globalbuffers), [`GpuBufferHandle`](/nebula/api/rendering-buffers/#gpubufferhandle), [`GpuBufferHeap`](/nebula/api/rendering-buffers/#gpubufferheap), [`UniformArrayBuffer<T>`](/nebula/api/rendering-buffers/#uniformarraybuffer-1), [`UniformBuffer<T>`](/nebula/api/rendering-buffers/#uniformbuffer-1)'''
+++

## EmitterShape {#emittershape}

```csharp
public enum EmitterShape : uint
```

Where particles start.

| Value | Description |
| -- | -- |
| `Point` | All at the same position. |
| `Box` | Anywhere in a box. |
| `Sphere` | Anywhere in a sphere. |
| `Cone` | Anywhere in a cone that stands on its tip. |
| `Ring` | On a flat circle. |

## GlobalBuffers {#globalbuffers}

```csharp
public sealed class GlobalBuffers
```

The buffers with the vertices and indices of all meshes, which each mesh has a part of.

| Member | Description |
| -- | -- |
| `GpuBufferHeap Vertices { get; }` |  |
| `GpuBufferHeap VertexPositions { get; }` |  |
| `GpuBufferHeap Indices { get; }` |  |
| `void Dispose()` |  |

## GpuBufferHandle {#gpubufferhandle}

```csharp
public readonly record struct GpuBufferHandle
```

Represents a handle to a GPU buffer allocation, providing information necessary to reference and validate a specific allocation within a GpuBufferHeap or GpuPooledBuffer.

| Member | Description |
| -- | -- |
| `readonly uint OffsetInBytes` | The offset (in bytes) within the GPU buffer where this allocation starts. |
| `readonly uint SizeInBytes` | The size of this allocation in bytes. |
| `readonly uint ElementSizeInBytes` | The size of a single element within this allocation in bytes. |
| `uint ElementOffset { get; }` | The offset (in elements) within the GPU buffer where this allocation starts. |
| `uint ElementCount { get; }` | How many elements are in this allocation. |
| `bool IsNull { get; }` | Determines if this handle is null (not allocated). |
| `static GpuBufferHandle Null { get; }` |  |
| `bool TryFormat(Span<char> destination, out int charsWritten, ReadOnlySpan<char> format, IFormatProvider? provider)` |  |

## GpuBufferHeap {#gpubufferheap}

```csharp
public sealed class GpuBufferHeap
```

Applies a sub allocation strategy for multiple sets of data within a single GPU buffer.

Allows for better memory usage and fewer buffer bindings by packing multiple resources (of the same type) into a single buffer.

When allocated, each resource is given an offset and size within the buffer, which can be used to bind the resource correctly.

Only the parts of the buffer that were used at some point take up memory, so it can be a lot larger than what is usually needed.

| Member | Description |
| -- | -- |
| `GpuBuffer UnderlyingBuffer { get; }` |  |
| `static GpuBufferHeap Create<T>(IGraphicsContext graphicsContext, ReadOnlySpan<byte> name, uint elementCount, GpuBufferUsage usage, uint alignment = 4, int maxBlocks = 4096)` |  |
| `static GpuBufferHeap Create(IGraphicsContext graphicsContext, ReadOnlySpan<byte> name, uint totalSizeInBytes, GpuBufferUsage usage, uint alignment = 4, int maxBlocks = 4096)` |  |
| `GpuBufferHandle Allocate<T>(uint elementCount)` |  |
| `GpuBufferHandle Allocate(uint elementCount, uint elementSize)` |  |
| `GpuBufferHandle AllocateWithData<T>(ReadOnlySpan<T> data)` |  |
| `GpuBufferHandle AllocateWithData(ReadOnlySpan<byte> data, uint dataStride)` |  |
| `void WriteData<T>(GpuBufferHandle handle, ReadOnlySpan<T> data, uint elementOffset = 0)` | Writes data to a specific handle, with support for partial updates and bounds checking. `elementOffset`: The offset WITHIN the allocation (in elements, not bytes). |
| `void Free(GpuBufferHandle handle)` |  |
| `int GetFreeBlockCount()` |  |
| `uint GetTotalFreeSpace()` |  |
| `float GetFragmentationRatio()` |  |
| `void Dispose()` |  |
| `bool TryFormat(Span<char> destination, out int charsWritten, ReadOnlySpan<char> format, IFormatProvider? provider)` |  |

## UniformArrayBuffer\<T\> {#uniformarraybuffer-1}

```csharp
public sealed class UniformArrayBuffer<T> : IDebugComponent
```

Wraps around a buffer and a uniform array of type T

| Member | Description |
| -- | -- |
| `UniformArrayBuffer(IGraphicsContext graphicsContext, ReadOnlySpan<byte> name, T[] uniforms)` |  |
| `T[] Uniforms` |  |
| `GpuBuffer Buffer { get; }` |  |
| `void Update()` |  |
| `void Destroy()` |  |
| `void RenderDebug(Entity entity)` |  |

## UniformBuffer\<T\> {#uniformbuffer-1}

```csharp
public sealed class UniformBuffer<T> : IDebugComponent
```

Wraps around a buffer and a uniform of type T

| Member | Description |
| -- | -- |
| `UniformBuffer(IGraphicsContext graphicsContext, ReadOnlySpan<byte> name, T uniform)` |  |
| `T Uniform` |  |
| `GpuBuffer Buffer { get; }` |  |
| `void Update()` |  |
| `void Destroy()` |  |
| `void RenderDebug(Entity entity)` |  |
