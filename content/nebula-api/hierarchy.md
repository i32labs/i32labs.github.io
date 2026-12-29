+++
title = 'Nebula.Hierarchy'
url = '/nebula/api/hierarchy/'
summary = '''[`ChildrenComponentEnumerator<T>`](/nebula/api/hierarchy/#childrencomponentenumerator-1), [`ChildrenTagEnumerator<T>`](/nebula/api/hierarchy/#childrentagenumerator-1), [`DescendantsEnumerator`](/nebula/api/hierarchy/#descendantsenumerator)'''
+++

## ChildrenComponentEnumerator\<T\> {#childrencomponentenumerator-1}

```csharp
public ref struct ChildrenComponentEnumerator<T>
```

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

| Member | Description |
| -- | -- |
| `DescendantsEnumerator(Entity root)` |  |
| `Entity Current { get; }` |  |
| `DescendantsEnumerator GetEnumerator()` |  |
| `bool MoveNext()` |  |
