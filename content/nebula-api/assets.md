+++
title = 'Nebula.Assets'
url = '/nebula/api/assets/'
summary = '''[`AssetEvent<TAsset>`](/nebula/api/assets/#assetevent-1), [`AssetGroup`](/nebula/api/assets/#assetgroup), [`AssetManager`](/nebula/api/assets/#assetmanager), [`AssetPath`](/nebula/api/assets/#assetpath), [`AssetProvider<TAsset, TData, TOptions>`](/nebula/api/assets/#assetprovider-3), [`AssetProvider<TAsset, TOptions>`](/nebula/api/assets/#assetprovider-2), [`AssetState`](/nebula/api/assets/#assetstate), [`EngineContent`](/nebula/api/assets/#enginecontent), [`Handle<T>`](/nebula/api/assets/#handle-1), [`IAsset`](/nebula/api/assets/#iasset), [`NoOptions`](/nebula/api/assets/#nooptions)'''
+++

## AssetEvent.AssetEventType {#assetevent-asseteventtype-1}

```csharp
public enum AssetEvent.AssetEventType
```

What happened to an asset. With [`AssetEvent.AssetEventType.Reloaded`](/nebula/api/assets/#assetevent-asseteventtype-1) the handle stays the same and only the asset behind it is new.

| Value | Description |
| -- | -- |
| `Added` | An asset has been added to the asset pool, or one that was loading is there now. |
| `Failed` | An asset that was loading can't be loaded. |
| `Reloaded` | An asset has been reloaded from disk, any dependencies on this asset should be reloaded. |
| `Removed` | An asset has been removed from the asset pool. |

## AssetEvent\<TAsset\> {#assetevent-1}

```csharp
public readonly record struct AssetEvent<TAsset>
```

The asset event is fired when certain modifications are made to [`Assets<T>`](/nebula/api/nebula/#assets-1). Listen to these events to perform tasks such as re-creating bind groups or pipelines.

| Member | Description |
| -- | -- |
| `AssetEvent(Handle<TAsset> Handle, AssetEvent.AssetEventType EventType)` |  |
| `Handle<TAsset> Handle { get; init; }` |  |
| `AssetEvent.AssetEventType EventType { get; init; }` |  |

## AssetGroup {#assetgroup}

```csharp
public sealed class AssetGroup
```

Loads multiple assets that belong together, such as everything in a level, and releases them together. Also tells when all of them are loaded.

| Member | Description |
| -- | -- |
| `AssetGroup(AssetManager manager)` | Loads multiple assets that belong together, such as everything in a level, and releases them together. Also tells when all of them are loaded. |
| `int Count { get; }` | Gets how many different assets were added. |
| `int FinishedCount { get; }` | Gets how many are done, including those that failed. |
| `int FailedCount { get; }` |  |
| `bool IsFinished { get; }` | True once none are loading anymore. Some of them could have failed. |
| `float Progress { get; }` | From 0 to 1, by the number of assets and not how large they are. |
| `Handle<TAsset> Load<TAsset>(AssetPath path)` | Loads an asset with [`AssetManager.Load`](/nebula/api/assets/#assetmanager) and adds it. That can be done any number of times for the same one. |
| `Handle<TAsset> Add<TAsset>(Handle<TAsset> handle)` | Adds an asset that was created or loaded without the group. The group releases it from now on, so don't call [`AssetManager.Release`](/nebula/api/assets/#assetmanager) for it as well. |
| `Handle<TAsset> Add<TAsset>(TAsset asset)` | Adds an asset that was just created, and releases it together with the others. |
| `Handle<Mesh> Add(MeshData data)` | Creates a mesh from a shape such as [`MeshData.Cuboid`](/nebula/api/meshing/#meshdata), the same way as if it was loaded. Release it once it's not needed anymore. `data`: Disposed afterwards, so it can't be used again. |
| `void Clear()` | Releases all assets, they are only kept if something else uses them. The group is empty afterwards, and can be used again. |
| `void Dispose()` |  |

## AssetManager {#assetmanager}

```csharp
public sealed class AssetManager
```

Has all assets. Loads them from files, and again when these change. Can only be used on the main thread.

| Member | Description |
| -- | -- |
| `TimeSpan MaxTimePerFrame { get; set; }` | How much of each frame can be used for assets that were loaded in the background. A single large one can still take longer than this. |
| `Handle<TAsset> Load<TAsset>(AssetPath path)` | Starts to load an asset in the background, unless it's loaded already. It has the options from 'assets.json'. The handle can be used right away. Until the asset is there, whatever uses it isn't shown or heard. Use [`AssetManager.GetState`](/nebula/api/assets/#assetmanager) or an [`AssetGroup`](/nebula/api/assets/#assetgroup) to find out when that is. Every call adds a reference, also if it was loaded already. Release each with [`AssetManager.Release`](/nebula/api/assets/#assetmanager), or load it with an [`AssetGroup`](/nebula/api/assets/#assetgroup) that does so. Otherwise it stays loaded. |
| `Handle<TAsset> LoadAndWait<TAsset>(AssetPath path)` | Loads an asset and waits for it, unless it's loaded already. It has the options from 'assets.json'. Use [`AssetManager.Load`](/nebula/api/assets/#assetmanager) while anything is shown, as this can take longer than a frame. Returns: A handle for [`AssetProvider.Fallback`](/nebula/api/assets/#assetprovider-2) if it can't be loaded, the reason is logged. |
| `Handle<TAsset> Add<TAsset>(TAsset asset)` | Adds an asset that was created in code. Release it once it's not needed anymore, the same as if it was loaded. |
| `Handle<Mesh> Add(MeshData data)` | Creates a mesh from a shape such as [`MeshData.Cuboid`](/nebula/api/meshing/#meshdata), the same way as if it was loaded. Release it once it's not needed anymore. `data`: Disposed afterwards, so it can't be used again. |
| `bool TryGet<TAsset>(Handle<TAsset> handle, out TAsset? asset)` | Gets an asset, or what is used in its place if it couldn't be loaded. Returns: False while it's loading, or if there is nothing to use. |
| `AssetState GetState<TAsset>(Handle<TAsset> handle)` |  |
| `void Release<TAsset>(Handle<TAsset> handle)` | Removes a reference to an asset, which is destroyed if there are no others. It can still be loading. |
| `void WaitForAll()` | Waits until everything that [`AssetManager.Load`](/nebula/api/assets/#assetmanager) was called for is there. |
| `void RegisterAssetProvider<TAsset, TOptions>(AssetProvider<TAsset, TOptions> provider)` | Adds support for a type of asset, which includes the storage for them. |
| `string GetFilePath(AssetPath path)` | Finds a file in 'Assets' to open it without an asset provider. Published apps have it in another folder. |
| `void Dispose()` |  |

## AssetPath {#assetpath}

```csharp
public readonly record struct AssetPath
```

Represents a typed asset path that may include an optional label for loading specific sub-assets from a single asset file.

| Member | Description |
| -- | -- |
| `string Path { get; }` |  |
| `string Label { get; }` |  |
| `implicit operator AssetPath(string assetPath)` |  |

## AssetProvider\<TAsset, TData, TOptions\> {#assetprovider-3}

```csharp
public abstract class AssetProvider<TAsset, TData, TOptions> : AssetProvider<TAsset, TOptions>
```

Loads one type of asset, in two steps. [`AssetProvider.Read`](/nebula/api/assets/#assetprovider-3) does everything that takes long, and [`AssetProvider.Create`](/nebula/api/assets/#assetprovider-3) only hands the result to the GPU or whatever else uses it.

| Member | Description |
| -- | -- |
| `abstract TData Read(AssetPath path, TOptions options)` | Reads the file and gets it ready for [`AssetProvider.Create`](/nebula/api/assets/#assetprovider-3). This has to work on any thread, also for multiple assets at once. It can't use the GPU or load other assets. Throw an exception if it can't be loaded, it's logged. |
| `abstract TAsset Create(TData data)` | Creates the asset. Always runs on the main thread, so it should be quick. Other assets can be loaded from here with [`AssetManager.Load`](/nebula/api/assets/#assetmanager), and this one is only used once they are there. |
| `virtual void Cook(TData data, Stream output)` | Writes what was read, to be used by [`AssetProvider.ReadCooked`](/nebula/api/assets/#assetprovider-3). Has to work on any thread. It's compressed afterwards. |
| `virtual TData ReadCooked(AssetPath path, Stream input)` | Reads what was written by [`AssetProvider.Cook`](/nebula/api/assets/#assetprovider-3), in place of [`AssetProvider.Read`](/nebula/api/assets/#assetprovider-3). The same rules apply. |

## AssetProvider\<TAsset, TOptions\> {#assetprovider-2}

```csharp
public abstract class AssetProvider<TAsset, TOptions>
```

The part of [`AssetProvider<TAsset, TData, TOptions>`](/nebula/api/assets/#assetprovider-3) that the asset manager uses. Inherit from that one to load a new type of asset.

| Member | Description |
| -- | -- |
| `virtual Handle<TAsset> Fallback { get; }` | What is used in place of an asset that can't be loaded. By default there is nothing. It should never be removed. |
| `virtual string? Name { get; }` | The name of this type of asset in 'assets.json' and for cooked files, such as 'textures'. Null if it's in neither. |
| `virtual ReadOnlySpan<string> CookedExtensions { get; }` | The files that are cooked when publishing, such as '.png'. By default there are none, and they are published as they are. |
| `virtual bool TrySetOption(ref TOptions options, string name, JsonElement value)` | Sets one of the options from 'assets.json'. Can be called from any thread. Returns: False if there is no option with this name. |
| `virtual IReadOnlyList<string> GetLabels(AssetPath path)` | Gets the names of all assets of this type in a file, when cooking it. Each is then read with its index as the label. Only needed for files that can have multiple, or none. |
| `virtual void AddDependencies(IncrementalHash hash, AssetPath path, TOptions options)` | Adds what the result depends on besides the file and its options, such as other files. It's cooked again if any of that changes. |

## AssetState {#assetstate}

```csharp
public enum AssetState : byte
```

What a handle refers to at the moment.

| Value | Description |
| -- | -- |
| `None` | Nothing, or something that was removed. |
| `Loading` | It isn't there yet, but will be later with the same handle. |
| `Loaded` |  |
| `Failed` | It couldn't be loaded. If there is a fallback for this type of asset, that is used in its place. |

## EngineContent {#enginecontent}

```csharp
public static class EngineContent
```

Finds the files that ship with the engine, such as its shaders and default font. They are copied to a 'Nebula' folder in the output of every project that uses the engine.

| Member | Description |
| -- | -- |
| `static string RootPath { get; }` | Gets the folder that contains the 'Nebula' folder. Set 'NEBULA\_ENGINE\_PATH' to the root of the repository to use the source files instead of the copies, so changes to them are picked up while running. Shaders are compiled with this as a search path, so any shader can include one from the engine with '#include "Nebula/Shaders/Assets/core.slang"'. |
| `static string GetPath(string path)` | Gets the full path of an engine file. `path`: The path within the engine, such as 'Shaders/UI/ui\_shader.slang'. |

## Handle\<T\> {#handle-1}

```csharp
public readonly struct Handle<T>
```

Refers to an asset. It doesn't keep it loaded, whoever loads or uses the asset has to do that.

| Member | Description |
| -- | -- |
| `static Handle<T> Null { get; }` | Never refers to an asset. Anything that uses it acts as if there was none. |
| `implicit operator ushort(Handle<T> value)` |  |
| `explicit operator Handle<T>(ushort value)` |  |
| `static bool operator Equality(Handle<T> left, Handle<T> right)` |  |
| `static bool operator Inequality(Handle<T> left, Handle<T> right)` |  |
| `ushort DangerousGet()` |  |

## IAsset {#iasset}

```csharp
public interface IAsset
```

Represents an asset that can be managed by the asset system.

| Member | Description |
| -- | -- |
| `string Label { get; }` | Gets the readable label for this asset. |
| `void Destroy()` | Called when this specific instance of the asset is destroyed. |

## NoOptions {#nooptions}

```csharp
public readonly record struct NoOptions
```

For types of assets that have no options of their own.
