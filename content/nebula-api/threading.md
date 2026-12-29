+++
title = 'Nebula.Threading'
url = '/nebula/api/threading/'
summary = '''[`IComponentJob<T1, T2, T3, T4>`](/nebula/api/threading/#icomponentjob-4), [`IComponentJob<T1, T2, T3>`](/nebula/api/threading/#icomponentjob-3), [`IComponentJob<T1, T2>`](/nebula/api/threading/#icomponentjob-2), [`IRangeJob`](/nebula/api/threading/#irangejob), [`JobPool`](/nebula/api/threading/#jobpool), [`ParallelQueryExtensions`](/nebula/api/threading/#parallelqueryextensions)'''
+++

## IComponentJob\<T1, T2, T3, T4\> {#icomponentjob-4}

```csharp
public interface IComponentJob<T1, T2, T3, T4>
```

Work for each entity of a query that doesn't depend on other entities, see [`ParallelQueryExtensions`](/nebula/api/threading/#parallelqueryextensions).

| Member | Description |
| -- | -- |
| `void Execute(int first, Span<T1> components1, Span<T2> components2, Span<T3> components3, Span<T4> components4)` | Called from multiple threads at once, all with the same job. Entities can't be created, removed or get other components in here. Other entities can be read, but only components that nothing writes to in the meantime. `first`: The index in the query of the first of these entities. |

## IComponentJob\<T1, T2, T3\> {#icomponentjob-3}

```csharp
public interface IComponentJob<T1, T2, T3>
```

Work for each entity of a query that doesn't depend on other entities, see [`ParallelQueryExtensions`](/nebula/api/threading/#parallelqueryextensions).

| Member | Description |
| -- | -- |
| `void Execute(int first, Span<T1> components1, Span<T2> components2, Span<T3> components3)` | Called from multiple threads at once, all with the same job. Entities can't be created, removed or get other components in here. Other entities can be read, but only components that nothing writes to in the meantime. `first`: The index in the query of the first of these entities. |

## IComponentJob\<T1, T2\> {#icomponentjob-2}

```csharp
public interface IComponentJob<T1, T2>
```

Work for each entity of a query that doesn't depend on other entities, see [`ParallelQueryExtensions`](/nebula/api/threading/#parallelqueryextensions).

| Member | Description |
| -- | -- |
| `void Execute(int first, Span<T1> components1, Span<T2> components2)` | Called from multiple threads at once, all with the same job. Entities can't be created, removed or get other components in here. Other entities can be read, but only components that nothing writes to in the meantime. `first`: The index in the query of the first of these entities. |

## IRangeJob {#irangejob}

```csharp
public interface IRangeJob
```

Work that can be split into ranges that don't depend on each other.

| Member | Description |
| -- | -- |
| `void Execute(int start, int end)` | Called from multiple threads at once, all with the same job. |

## JobPool {#jobpool}

```csharp
public static class JobPool
```

Spreads work over threads that are kept around, and waits until all of it is done. Unlike `Parallel` this never allocates, so it can be used in every frame.

| Member | Description |
| -- | -- |
| `static void Run<TJob>(ref TJob job, int count, int batchSize)` | Runs a job for everything from 0 up to `count`. Can be called from inside of a job or from multiple threads, but only one of them is spread over threads at a time. `batchSize`: How much each thread does before it gets more. Waking up threads takes a few microseconds, so this should take longer than that. Nothing is spread over threads if there is only enough for one. |

## ParallelQueryExtensions {#parallelqueryextensions}

```csharp
public static class ParallelQueryExtensions
```

Spreads the entities of a query over threads. Frent keeps the components of entities of the same kind next to each other, so each thread gets a part of those.

| Member | Description |
| -- | -- |
| `int RunParallel<TJob, T1, T2>(this Query query, ref TJob job, int batchSize = 1024)` | Runs a job for everything from 0 up to `count`. Can be called from inside of a job or from multiple threads, but only one of them is spread over threads at a time. `batchSize`: How much each thread does before it gets more. Waking up threads takes a few microseconds, so this should take longer than that. Nothing is spread over threads if there is only enough for one. |
| `int RunParallel<TJob, T1, T2, T3>(this Query query, ref TJob job, int batchSize = 1024)` | Runs a job for everything from 0 up to `count`. Can be called from inside of a job or from multiple threads, but only one of them is spread over threads at a time. `batchSize`: How much each thread does before it gets more. Waking up threads takes a few microseconds, so this should take longer than that. Nothing is spread over threads if there is only enough for one. |
| `int RunParallel<TJob, T1, T2, T3, T4>(this Query query, ref TJob job, int batchSize = 1024)` | Runs a job for everything from 0 up to `count`. Can be called from inside of a job or from multiple threads, but only one of them is spread over threads at a time. `batchSize`: How much each thread does before it gets more. Waking up threads takes a few microseconds, so this should take longer than that. Nothing is spread over threads if there is only enough for one. |
