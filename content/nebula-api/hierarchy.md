+++
title = 'Nebula.Hierarchy'
url = '/nebula/api/hierarchy/'
summary = '''[`ChildrenComponentEnumerator<T>`](/nebula/api/hierarchy/#childrencomponentenumerator-1), [`ChildrenTagEnumerator<T>`](/nebula/api/hierarchy/#childrentagenumerator-1), [`DescendantsEnumerator`](/nebula/api/hierarchy/#descendantsenumerator)'''
+++

## ChildrenComponentEnumerator\<T\> {#childrencomponentenumerator-1}

```csharp
public ref struct ChildrenComponentEnumerator<T>
```

All entities below another one that have a component, no matter how deep. Finish one of these loops before you start the next, as all of them share a list on each thread.

| Member | Description |
| -- | -- |
| `ChildrenComponentEnumerator(Entity root)` |  |
| `Entity Current { get; }` |  |
| `ChildrenComponentEnumerator<T> GetEnumerator()` |  |
| `bool MoveNext()` |  |

## ChildrenTagEnumerator\<T\> {#childrentagenumerator-1}

```csharp
public ref struct ChildrenTagEnumerator<T>
```

All entities below another one that have a tag, no matter how deep. Finish one of these loops before you start the next, as all of them share a list on each thread.

| Member | Description |
| -- | -- |
| `ChildrenTagEnumerator(Entity root)` |  |
| `Entity Current { get; }` |  |
| `ChildrenTagEnumerator<T> GetEnumerator()` |  |
| `bool MoveNext()` |  |

## DescendantsEnumerator {#descendantsenumerator}

```csharp
public ref struct DescendantsEnumerator
```

All entities below another one, no matter how deep. Finish one of these loops before you start the next, as all of them share a list on each thread.

| Member | Description |
| -- | -- |
| `DescendantsEnumerator(Entity root)` |  |
| `Entity Current { get; }` |  |
| `DescendantsEnumerator GetEnumerator()` |  |
| `bool MoveNext()` |  |
