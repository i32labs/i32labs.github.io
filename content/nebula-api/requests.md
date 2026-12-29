+++
title = 'Nebula.Requests'
url = '/nebula/api/requests/'
summary = '''[`TransformRequest`](/nebula/api/requests/#transformrequest)'''
+++

## TransformRequest {#transformrequest}

```csharp
public readonly record struct TransformRequest
```

Add this to an entity to "teleport" it so to a specified position in the next frame. Entity needs at least a Transform3D

| Member | Description |
| -- | -- |
| `TransformRequest(Vector3 Position)` | Add this to an entity to "teleport" it so to a specified position in the next frame. Entity needs at least a Transform3D. |
| `Vector3 Position { get; init; }` |  |
| `void Update(Entity self, ref Transform3D transform)` |  |
