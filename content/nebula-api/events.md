+++
title = 'Nebula.Events'
url = '/nebula/api/events/'
summary = '''[`IPairEvent<TEvent>`](/nebula/api/events/#ipairevent-1), [`PairEvents<TEvent, TComponent>`](/nebula/api/events/#pairevents-2), [`WorldEventExtensions`](/nebula/api/events/#worldeventextensions)'''
+++

## IPairEvent\<TEvent\> {#ipairevent-1}

```csharp
public interface IPairEvent<TEvent>
```

An event that is about two entities, such as a collision. It's only sent once, and can be read from the side of either.

| Member | Description |
| -- | -- |
| `Entity Self { get; }` |  |
| `Entity Other { get; }` |  |
| `TEvent Swap()` | Gets the same event from the side of the other entity. |

## PairEvents.Enumerator {#pairevents-enumerator-2}

```csharp
public ref struct PairEvents.Enumerator
```

Looks at each event from both sides, so one where both entities have the component comes up twice. Allocates nothing.

| Member | Description |
| -- | -- |
| `Enumerator(ReadOnlySpan<TEvent> events)` | Looks at each event from both sides, so one where both entities have the component comes up twice. Allocates nothing. |
| `TEvent Current { get; }` |  |
| `bool MoveNext()` |  |

## PairEvents\<TEvent, TComponent\> {#pairevents-2}

```csharp
public readonly ref struct PairEvents<TEvent, TComponent>
```

The events of entities with a certain component, see [`WorldEventExtensions.Read`](/nebula/api/events/#worldeventextensions).

| Member | Description |
| -- | -- |
| `PairEvents(ReadOnlySpan<TEvent> events)` | The events of entities with a certain component, see [`WorldEventExtensions.Read`](/nebula/api/events/#worldeventextensions). |
| `PairEvents.Enumerator GetEnumerator()` |  |

## WorldEventExtensions {#worldeventextensions}

```csharp
public static class WorldEventExtensions
```

Events are for things that happen, which others may want to react to without having to know each other. Any struct can be one. They can be read by anyone until the end of the frame, and are gone afterwards.

| Member | Description |
| -- | -- |
| `void Send<TEvent>(this World world, in TEvent data)` | Sends an event to everything that reads it later in the same frame. Only for the main thread. |
| `ReadOnlySpan<TEvent> Read<TEvent>(this World world)` | Gets every event of a type that was sent so far in this frame. Its entities can already be deleted. |
| `PairEvents<TEvent, TComponent> Read<TEvent, TComponent>(this World world)` | Gets the events of entities with a certain component, which is always [`IPairEvent.Self`](/nebula/api/events/#ipairevent-1). If both have it, then there is one for each of them. The other entity can already be deleted. |
