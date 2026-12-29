+++
title = 'Nebula.Hierarchy'
url = '/nebula/api/hierarchy/'
summary = '''[`ChildrenComponentEnumerator<T>`](/nebula/api/hierarchy/#childrencomponentenumerator-1), [`ChildrenTagEnumerator<T>`](/nebula/api/hierarchy/#childrentagenumerator-1), [`DescendantsEnumerator`](/nebula/api/hierarchy/#descendantsenumerator)'''
+++

## ChildrenComponentEnumerator\<T\> {#childrencomponentenumerator-1}

```csharp
public ref struct ChildrenComponentEnumerator<T>
```

All entities below another one that have a component, no matter how deep. Loops over them can be inside of each other.

| Member | Description |
| -- | -- |
| `ChildrenComponentEnumerator(Entity root)` |  |
| `Entity Current { get; }` |  |
| `ChildrenComponentEnumerator<T> GetEnumerator()` |  |
| `bool MoveNext()` |  |
| `void Dispose()` | Lets the next loop reuse the memory of this one. A foreach does this by itself. |

## ChildrenTagEnumerator\<T\> {#childrentagenumerator-1}

```csharp
public ref struct ChildrenTagEnumerator<T>
```

All entities below another one that have a tag, no matter how deep. Loops over them can be inside of each other.

| Member | Description |
| -- | -- |
| `ChildrenTagEnumerator(Entity root)` |  |
| `Entity Current { get; }` |  |
| `ChildrenTagEnumerator<T> GetEnumerator()` |  |
| `bool MoveNext()` |  |
| `void Dispose()` | Lets the next loop reuse the memory of this one. A foreach does this by itself. |

## DescendantsEnumerator {#descendantsenumerator}

```csharp
public ref struct DescendantsEnumerator
```

All entities below another one, no matter how deep. Loops over them can be inside of each other.

| Member | Description |
| -- | -- |
| `DescendantsEnumerator(Entity root)` |  |
| `Entity Current { get; }` |  |
| `DescendantsEnumerator GetEnumerator()` |  |
| `bool MoveNext()` |  |
| `void Dispose()` | Lets the next loop reuse the memory of this one. A foreach does this by itself. |
