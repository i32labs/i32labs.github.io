+++
title = 'Nebula'
url = '/nebula/api/nebula/'
summary = '''[`Assets<T>`](/nebula/api/nebula/#assets-1), [`EarlyUpdate`](/nebula/api/nebula/#earlyupdate), [`EngineConfig`](/nebula/api/nebula/#engineconfig), [`EngineStatus`](/nebula/api/nebula/#enginestatus), [`GraphicsQuality`](/nebula/api/nebula/#graphicsquality), [`HeadlessConfig`](/nebula/api/nebula/#headlessconfig), [`IApp`](/nebula/api/nebula/#iapp), [`LateUpdate`](/nebula/api/nebula/#lateupdate), [`NebulaEngine`](/nebula/api/nebula/#nebulaengine), [`NebulaUniformProvider`](/nebula/api/nebula/#nebulauniformprovider), [`Scene`](/nebula/api/nebula/#scene), [`Update`](/nebula/api/nebula/#update)'''
+++

## Assets.AssetsEnumerator {#assets-assetsenumerator-1}

```csharp
public struct Assets.AssetsEnumerator
```

Skips assets that are still loading or that failed. The handles it returns don't count as a reference.

| Member | Description |
| -- | -- |
| `AssetsEnumerator(Assets<T> assets)` | Skips assets that are still loading or that failed. The handles it returns don't count as a reference. |
| `ValueTuple<Handle<T>, T> Current { get; }` |  |
| `Assets.AssetsEnumerator GetEnumerator()` |  |
| `bool MoveNext()` |  |

## Assets\<T\> {#assets-1}

```csharp
public sealed class Assets<T>
```

All loaded assets of one type, with a count of the references to each. Games mostly use [`AssetManager`](/nebula/api/assets/#assetmanager) instead, which has one of these for every type.

| Member | Description |
| -- | -- |
| `int Count { get; }` | Gets the number of assets loaded. |
| `event EventHandler<AssetEvent<T>> AssetsModified` |  |
| `Assets.AssetsEnumerator GetEnumerator()` | Enumerate all assets within this collection that are loaded. Note that this is not a snapshot; if assets are added or removed during enumeration, they may or may not be included in the enumeration. |
| `Handle<T> Add(T asset)` |  |
| `AssetState GetState(Handle<T> id)` |  |
| `bool Exists(Handle<T> id)` | If the handle refers to anything. That could still be loading, use [`Assets.TryGet`](/nebula/api/nebula/#assets-1) if it has to be there. |
| `bool TryGet(Handle<T> id, out T asset)` | Gets an asset, or what is used in its place if it couldn't be loaded. Returns: False while it's loading, or if there is nothing to use. |
| `void AddReference(Handle<T> id)` | Increment reference count for an existing asset. |
| `void Release(Handle<T> id)` | Removes a reference to an asset, which is destroyed if there are no others. It can still be loading. |

## EarlyUpdate {#earlyupdate}

```csharp
public class EarlyUpdate
```

For components that are updated first, before [`Update`](/nebula/api/nebula/#update).

## EngineConfig {#engineconfig}

```csharp
public readonly struct EngineConfig
```

What the engine starts with. Only a few of these can be changed later, which [`NebulaEngine`](/nebula/api/nebula/#nebulaengine) has as well.

| Member | Description |
| -- | -- |
| `EngineConfig()` |  |
| `string AppName { get; init; }` |  |
| `int WindowWidth { get; init; }` | How wide the window is on a display without scaling. On others it has more pixels, so it looks as large there. |
| `int WindowHeight { get; init; }` | How wide the window is on a display without scaling. On others it has more pixels, so it looks as large there. |
| `LogLevel LogLevel { get; init; }` |  |
| `GpuTextureFormat SurfaceFormat { get; init; }` |  |
| `GpuTextureFormat RenderFormat { get; init; }` |  |
| `GraphicsQuality? Quality { get; init; }` | How good the scene looks at the start. By default that's [`GraphicsQuality.Low`](/nebula/api/nebula/#graphicsquality) for an integrated GPU and [`GraphicsQuality.High`](/nebula/api/nebula/#graphicsquality) for any other, and also with [`EngineConfig.Headless`](/nebula/api/nebula/#engineconfig) to draw the same everywhere. |
| `bool VSync { get; init; }` | Shows each frame when the display is ready for it, which limits the frame rate to that of the display. Without it frames are shown right away, for the lowest latency and to see how long they really take. |
| `HeadlessConfig? Headless { get; init; }` | Runs without showing a window, for automated tests. Null runs normally. |
| `ushort ConstantBufferCount { get; init; }` |  |
| `bool ShaderDebugInfo { get; init; }` | Embeds the source and debug info in compiled shaders, for debugging them in tools like PIX and RenderDoc. On by default in debug builds only. |
| `uint MaxBonesPerSkeleton { get; init; }` | How many bones can contribute to the skeleton for skinned mesh rendering. |
| `uint MaxSkinnedMeshes { get; init; }` | How many skinned meshes can be rendered at once. |

## EngineStatus {#enginestatus}

```csharp
public enum EngineStatus
```

What the engine is doing at the moment.

| Value | Description |
| -- | -- |
| `Initializing` | Engine is not initialized, meaning it has not been started yet. |
| `Rendering` | Engine is running, meaning it is processing events and rendering frames. |
| `Unloading` | Engine has stopped rendering, and has started cleaning up resources. |
| `Dead` | Engine is dead, meaning it has been disposed and cannot be used anymore. |

## GraphicsQuality {#graphicsquality}

```csharp
public enum GraphicsQuality
```

How good the scene looks, and with that how long the GPU needs for it. Can be changed at any time with [`NebulaEngine.Quality`](/nebula/api/nebula/#nebulaengine).

| Value | Description |
| -- | -- |
| `Low` | For integrated GPUs. The scene has fewer pixels than the window, but not the UI. |
| `Medium` | Less smooth edges and shadows with less detail. |
| `High` |  |

## HeadlessConfig {#headlessconfig}

```csharp
public sealed record HeadlessConfig
```

How to run without showing a window: as fast as possible, without mouse or window input, and with the same time between all frames so that every run draws the same. Only the order things are drawn in can differ, which may change a few pixels along edges a tiny bit.

| Member | Description |
| -- | -- |
| `int Frames { get; init; }` | How many frames to run before closing. |
| `float DeltaTime { get; init; }` | The time between frames in seconds. |
| `string? ScreenshotPath { get; init; }` | Where to save the last frame as a PNG, null to not save it. |
| `string? AudioPath { get; init; }` | Where to save everything that would have been heard as a WAV, null to not save it. |
| `static HeadlessConfig? FromArguments(ReadOnlySpan<string> args)` | Reads `--headless [screenshot.png]`, `--frames count` and `--audio sound.wav`, other arguments are left to the app. Returns: Null if the arguments don't ask to run headless. |

## IApp {#iapp}

```csharp
public interface IApp
```

The game itself. The engine calls these methods, which are all optional.

| Member | Description |
| -- | -- |
| `void ConfigureUniforms(NebulaUniformProvider uniformProvider)` | Adds uniforms, which components and queries can use. Called before [`IApp.Initialize`](/nebula/api/nebula/#iapp). |
| `void Initialize(NebulaEngine engine)` | Called once when the engine is ready. Create everything here that has shaders of its own, as published games only have the ones that exist by then. |
| `void OnWindowResize(NebulaEngine engine, int width, int height)` | Called when the window has another size, in pixels. |
| `void EarlyUpdate(NebulaEngine engine, float deltaTime)` | Called first in each frame, before components with [`EarlyUpdate`](/nebula/api/nebula/#earlyupdate). |
| `void Update(NebulaEngine engine, float deltaTime)` | Called in each frame, before components with [`Update`](/nebula/api/nebula/#update). Most of a game belongs here. |
| `void LateUpdate(NebulaEngine engine, float deltaTime)` | Called once everything has moved, before components with [`LateUpdate`](/nebula/api/nebula/#lateupdate). |
| `void Render(NebulaEngine engine, GpuTexture surfaceTexture, GpuTexture? multiSampleTexture)` | Draws the frame, usually with a [`SceneRenderer`](/nebula/api/rendering/#scenerenderer). |
| `void Destroy(NebulaEngine engine)` | Called once when the game ends. |

## LateUpdate {#lateupdate}

```csharp
public class LateUpdate
```

For components that need to know where everything is in this frame.

## NebulaEngine {#nebulaengine}

```csharp
public class NebulaEngine
```

Opens the window, runs the game and has all other parts of the engine.

| Member | Description |
| -- | -- |
| `NebulaEngine(IApp app, EngineConfig config)` |  |
| `Vector2 DeltaCursorPosition` | How far the mouse moved since the last frame, as reported by the mouse itself. This is finer than the position of the cursor, and goes on at the edge of the screen. |
| `Vector2 DeltaWheelPosition` | How far the mouse wheel turned since the last frame, unless that was meant for another app or the debug windows. |
| `World World { get; }` | Gets all entities and their components. |
| `EngineStatus Status { get; }` | Gets what the engine is doing at the moment. |
| `Window Window { get; }` | Gets the window, with its keyboard and mouse. |
| `IGraphicsContext GraphicsContext { get; }` | Gets the GPU, for creating buffers and textures or drawing without a scene. |
| `AssetManager Assets { get; }` | Loads, adds and releases assets. |
| `PhysicsWorld Physics { get; }` | Casts rays and connects bodies. Entities get a body with [`PhysicsBody`](/nebula/api/physics-components/#physicsbody). |
| `AudioManager Audio { get; }` | Plays sounds that don't belong to an entity. |
| `NetworkManager Network { get; }` | Connects to other players. |
| `Time Time { get; }` | How long frames take, and how long the app has been running. |
| `GpuTextureFormat SurfaceFormat { get; }` |  |
| `GpuTextureFormat RenderFormat { get; }` |  |
| `GraphicsQuality Quality { get; set; }` | How good the scene looks. A change is used from the next frame on, which takes a bit longer than others. |
| `bool IsMultisampled { get; set; }` | Whether the edges of objects are smooth, with as many samples as the [`NebulaEngine.Quality`](/nebula/api/nebula/#nebulaengine) has. Turn it off for flat pictures, which don't have any edges but still take a lot longer with it. A change is used from the next frame on. |
| `bool IsWireframe { get; set; }` | Draws only the edges of the triangles in the scene, for debugging. A change takes a bit longer than other frames. |
| `ushort MultiSampleCount { get; }` |  |
| `bool IsHeadless { get; }` | If the engine runs without showing a window, see [`EngineConfig.Headless`](/nebula/api/nebula/#engineconfig). |
| `Vector2 LastCursorPosition { get; }` |  |
| `event EventHandler<Key> KeyUp` | Called when a key is let go, before the next frame. Not if it was meant for the UI, such as while typing. Use [`Input`](/nebula/api/windowing/#input) for what a player does. |
| `void Run()` |  |
| `void Exit()` | Closes the app once the current frame is done. |
| `void SaveScreenshot(string path)` | Saves the current frame as a PNG once it's drawn. |

## NebulaUniformProvider {#nebulauniformprovider}

```csharp
public class NebulaUniformProvider
```

A customized uniform provider, using a dictionary.

| Member | Description |
| -- | -- |
| `NebulaUniformProvider Add<T>(T obj)` | Adds a uniform to this uniform provider. `obj`: The object to add as a uniform. Returns: This instance, for method chaining. |
| `NebulaUniformProvider Add(Type type, object object)` | Adds a uniform to this uniform provider. `type`: The type of uniform to add as. `object`: The object to add as a uniform. Returns: This instance, for method chaining. |
| `T? GetUniform<T>()` | Gets a uniform from this uniform provider. Returns: The uniform instance. |
| `object GetUniform(Type type)` | Gets a uniform from this uniform provider. `type`: The type of uniform to get. Returns: The uniform instance. |

## Scene {#scene}

```csharp
public sealed class Scene
```

Entities and assets that belong together and are removed together, such as a level, a menu or a part of a larger world. Any number of them can exist at the same time, and everything that isn't in one stays until it's removed by itself.

| Member | Description |
| -- | -- |
| `Scene(NebulaEngine engine)` |  |
| `Scene(World world, AssetManager assets)` |  |
| `AssetGroup Assets { get; }` | What the scene uses, for as long as it exists. |
| `int EntityCount { get; }` | How many entities were added, without those that are deleted. |
| `Entity Add(Entity entity)` | Makes an entity part of the scene. Its children don't have to be added, as they are always deleted with their parent. |
| `void Remove(Entity entity)` | Makes an entity stay after the scene is gone, for example to add it to another one. To get rid of an entity just delete it. |
| `void DeleteEntities()` | Deletes all entities, but keeps the assets. This makes space for the next scene, while those that both use don't have to be loaded again. |
| `void Dispose()` | Deletes all entities and releases the assets. |

## Update {#update}

```csharp
public class Update
```

For components that are updated in every frame, such as with `[Update]` above their method. Physics has already moved everything by then, and what is seen of it follows right after.
