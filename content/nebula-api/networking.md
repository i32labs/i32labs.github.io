+++
title = 'Nebula.Networking'
url = '/nebula/api/networking/'
summary = '''[`Interpolator<T>`](/nebula/api/networking/#interpolator-1), [`NetworkManager`](/nebula/api/networking/#networkmanager), [`NetworkState`](/nebula/api/networking/#networkstate), [`Networked`](/nebula/api/networking/#networked)'''
+++

## Interpolator\<T\> {#interpolator-1}

```csharp
public delegate T? Interpolator<T>(in T? from, in T? to, float amount);
```

Gets a value between two others, where `amount` goes from 0 to 1.

## NetworkManager {#networkmanager}

```csharp
public sealed class NetworkManager
```

Shares entities with other players. One of them is the host, who the others join. Everyone can add entities with a [`Networked`](/nebula/api/networking/#networked) component, and is the only one who can change those. The host passes everything on.

Everything is registered before connecting, and in the same order for everyone. This is updated by the engine.

| Member | Description |
| -- | -- |
| `NetworkManager(World world, ILogger logger)` |  |
| `const int DefaultPort` |  |
| `const byte HostPlayer` | Which player the host is. |
| `const int TickRate` | How many times per second changes are sent. |
| `NetworkState State { get; }` |  |
| `bool IsHost { get; }` | If this is the host of a game that others can join. |
| `bool IsGuest { get; }` | If someone else is the host. Otherwise, also while offline, what everyone shares is up to this player. |
| `byte Player { get; }` | Which player this is. |
| `IReadOnlyList<byte> Players { get; }` | Everyone in the game, including this player. Empty while not connected. |
| `int Ping { get; }` | How long it takes to get an answer from the host, in milliseconds. |
| `event Action Connected` | Called when others can join, or after joining a host. Its entities are created right after. |
| `event Action<string> Disconnected` | Called with a reason when joining didn't work or the connection was lost, but not after [`NetworkManager.Disconnect`](/nebula/api/networking/#networkmanager). The entities of others are gone. |
| `event Action<byte> PlayerJoined` | Called when someone else has joined. |
| `event Action<byte> PlayerLeft` | Called when someone else has left. Their entities are gone. |
| `void RegisterKind(string kind, Func<World, byte, Entity> create, int maxPerPlayer = 1024)` | Sets how to create an entity that someone else has added. The components that are synced don't have to be on it yet. `kind`: What is used for [`Networked`](/nebula/api/networking/#networked). `create`: Creates it in the world, for a player. `maxPerPlayer`: How many of them each player can have at once. Those that add more are disconnected, so nobody can fill up the memory of others. |
| `void SyncComponent<T>(Interpolator<T>? interpolate = null, Predicate<T>? isValid = null)` | Keeps a type of component the same for everyone, on all entities that are [`Networked`](/nebula/api/networking/#networked). This is already done for [`Transform3D`](/nebula/api/components/#transform3d). All of its fields are sent the way they are in memory, so it can't have any that only mean something on this computer, such as handles and entities. `interpolate`: Makes changes smooth, without it they are shown the way they arrive. `isValid`: Checks what others send, which can be anything. Those that send something wrong are disconnected. |
| `void RegisterMessage<T>(Action<byte, T> handle)` | Sets what to do with a message that was sent by [`NetworkManager.SendToHost`](/nebula/api/networking/#networkmanager) or [`NetworkManager.SendToOthers`](/nebula/api/networking/#networkmanager). The same applies to its fields as for [`NetworkManager.SyncComponent`](/nebula/api/networking/#networkmanager). `handle`: Called with the player that sent it. They can send anything, so check it first. |
| `void ClearRegistrations()` | Forgets everything that was registered, to register something else for another level or scene. Only those who have registered the same can play together. |
| `bool Host(int port = 7777, int maxPlayers = 16)` | Lets others join. `maxPlayers`: Including this one. Returns: False if that's not possible, such as when the port is in use by another app. |
| `bool Join(string address, int port = 7777)` | Starts to join a host. Either [`NetworkManager.Connected`](/nebula/api/networking/#networkmanager) or [`NetworkManager.Disconnected`](/nebula/api/networking/#networkmanager) is called after a while. `address`: An IP address or a host name. Returns: False if the address can't be right. |
| `void Disconnect()` | Leaves the game, or ends it for everyone as the host. The entities of others are deleted. |
| `void SendToHost<T>(T message)` | Sends a message to the host. If that's this player, or while offline, it's handled right away. |
| `void SendToOthers<T>(T message)` | Sends a message to everyone else. |
| `void Dispose()` |  |

## NetworkState {#networkstate}

```csharp
public enum NetworkState
```

If there is a connection to other players.

| Value | Description |
| -- | -- |
| `Offline` |  |
| `Connecting` | Waiting for an answer of the host. |
| `Connected` |  |

## Networked {#networked}

```csharp
public record struct Networked : IDebugComponent
```

Add this to an entity to share it with everyone in the same game. They get an entity of the same kind, and all components that [`NetworkManager.SyncComponent`](/nebula/api/networking/#networkmanager) was called for are kept the same as on this one. Nothing happens while not connected.

| Member | Description |
| -- | -- |
| `Networked(string Kind)` | Add this to an entity to share it with everyone in the same game. They get an entity of the same kind, and all components that [`NetworkManager.SyncComponent`](/nebula/api/networking/#networkmanager) was called for are kept the same as on this one. Nothing happens while not connected. `Kind`: What others create for it, see [`NetworkManager.RegisterKind`](/nebula/api/networking/#networkmanager). |
| `string Kind { get; set; }` | What others create for it, see [`NetworkManager.RegisterKind`](/nebula/api/networking/#networkmanager). |
| `uint Id { get; }` | The same for everyone, 0 until it has been shared. |
| `byte Owner { get; }` | The player that added it, who is the only one that can change it. |
| `bool IsRemote { get; }` | If it was added by someone else. Changes to its synced components are overwritten. |
| `void RenderDebug(Entity entity)` |  |
