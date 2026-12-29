+++
title = 'Nebula.Components'
url = '/nebula/api/components/'
summary = '''[`ChildOf`](/nebula/api/components/#childof), [`ContainmentType`](/nebula/api/components/#containmenttype), [`EntityName`](/nebula/api/components/#entityname), [`Frustum`](/nebula/api/components/#frustum), [`GlobalTransform`](/nebula/api/components/#globaltransform), [`IDebugComponent`](/nebula/api/components/#idebugcomponent), [`IDebugComponent2<T>`](/nebula/api/components/#idebugcomponent2-1), [`IProjection`](/nebula/api/components/#iprojection), [`ISerializableComponent`](/nebula/api/components/#iserializablecomponent), [`InheritedVisibility`](/nebula/api/components/#inheritedvisibility), [`Orthographic`](/nebula/api/components/#orthographic), [`OrthographicProjection`](/nebula/api/components/#orthographicprojection), [`Perspective`](/nebula/api/components/#perspective), [`PerspectiveProjection`](/nebula/api/components/#perspectiveprojection), [`Projection`](/nebula/api/components/#projection), [`RequiredComponents`](/nebula/api/components/#requiredcomponents), [`Time`](/nebula/api/components/#time), [`Transform2D`](/nebula/api/components/#transform2d), [`Transform3D`](/nebula/api/components/#transform3d), [`TransformExtensions`](/nebula/api/components/#transformextensions), [`ViewVisibility`](/nebula/api/components/#viewvisibility), [`Visibility`](/nebula/api/components/#visibility)'''
+++

## ChildOf {#childof}

```csharp
public readonly record struct ChildOf
```

Makes this entity a child of another, which is deleted together with it. This is also the case if the parent is already gone. To move it to another parent, remove this component and add a new one.

| Member | Description |
| -- | -- |
| `ChildOf(Entity Parent)` | Makes this entity a child of another, which is deleted together with it. This is also the case if the parent is already gone. To move it to another parent, remove this component and add a new one. |
| `Entity Parent { get; init; }` |  |
| `void Init(Entity self)` |  |

## ContainmentType {#containmenttype}

```csharp
public enum ContainmentType
```

Indicates the extent to which bounding volumes intersect or contain one another.

| Value | Description |
| -- | -- |
| `Disjoint` | Indicates there is no overlap between the bounding volumes. |
| `Contains` | Indicates that one bounding volume completely contains the other. |
| `Intersects` | Indicates that the bounding volumes partially overlap. |

## EntityName {#entityname}

```csharp
public record struct EntityName : IDebugComponent, ISerializableComponent
```

What an entity is called in the debug windows.

| Member | Description |
| -- | -- |
| `EntityName(string Name)` | What an entity is called in the debug windows. |
| `string Name { get; set; }` |  |
| `ReadOnlySpan<byte> SerializableName { get; }` |  |
| `void Serialize(Utf8JsonWriter writer)` |  |
| `static void Deserialize(ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer)` |  |
| `void RenderDebug(Entity entity)` |  |

## Frustum {#frustum}

```csharp
public record struct Frustum
```

Defines a viewing frustum using six planes.

| Member | Description |
| -- | -- |
| `Plane Near` | The near Plane defines the boundary for the closest content within the frustum. |
| `Plane Far` | The far Plane defines the boundary for the farthest content within the frustum. |
| `Plane Right` | The right Plane defines the boundary for the rightmost content within the frustum. |
| `Plane Left` | The left Plane defines the boundary for the leftmost content within the frustum. |
| `Plane Top` | The top Plane defines the boundary for the topmost content within the frustum. |
| `Plane Bottom` | The bottom Plane defines the boundary for the bottommost content within the frustum. |
| `static Frustum Identity { get; }` |  |
| `static Frustum FromViewProjection(Matrix4x4 viewProjection)` | Creates a frustum from a view-projection matrix using the Gribb-Hartmann method. |
| `static Frustum FromViewProjectionCustomFar(Matrix4x4 viewProjection, Vector3 viewTranslation, Vector3 viewBackward, float far)` | Creates a frustum from a view-projection matrix using the Gribb-Hartmann method, with a custom far plane distance. |
| `ContainmentType Contains(Vector3 point)` |  |
| `bool Intersects(Vector3 center, float radius)` | Gets whether any part of a sphere might be inside. It can be wrong about those just outside of a corner. |

## GlobalTransform {#globaltransform}

```csharp
public record struct GlobalTransform : IDebugComponent
```

Represents the transform of this entity in world space. This is automatically updated by the engine based on the entity's Transform2D or Transform3D component. Do not modify this component directly.

| Member | Description |
| -- | -- |
| `GlobalTransform(Matrix4x4 Model)` | Represents the transform of this entity in world space. This is automatically updated by the engine based on the entity's Transform2D or Transform3D component. Do not modify this component directly. |
| `GlobalTransform()` |  |
| `Matrix4x4 Model { get; set; }` |  |
| `static GlobalTransform Identity { get; }` |  |
| `Vector3 GetAsTranslation()` |  |
| `void RenderDebug(Entity entity)` |  |

## IDebugComponent {#idebugcomponent}

```csharp
public interface IDebugComponent
```

Shows a component in the scene explorer, where its values can also be changed.

| Member | Description |
| -- | -- |
| `void RenderDebug(Entity entity)` |  |

## IDebugComponent2\<T\> {#idebugcomponent2-1}

```csharp
public interface IDebugComponent2<T>
```

| Member | Description |
| -- | -- |
| `void RenderDebug(Entity entity, T? argument)` |  |

## IProjection {#iprojection}

```csharp
public interface IProjection
```

How a camera turns the world into a flat image.

| Member | Description |
| -- | -- |
| `Matrix4x4 GetProjectionMatrix()` | Calculates the projection matrix for the projection. The depth is 1 at the near plane and 0 at the far plane. Floats are the most precise close to 0, which makes up for most of the depth range being used up close to the camera. |

## ISerializableComponent {#iserializablecomponent}

```csharp
public interface ISerializableComponent
```

A component that can be written to JSON and read again, once it is part of the [`SerializableComponentRegistry`](/nebula/api/registry/#serializablecomponentregistry).

| Member | Description |
| -- | -- |
| `ReadOnlySpan<byte> SerializableName { get; }` |  |
| `void Serialize(Utf8JsonWriter writer)` |  |
| `static void Deserialize(ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer)` |  |

## InheritedVisibility {#inheritedvisibility}

```csharp
public record struct InheritedVisibility
```

Weather an entity is visible or not, after evaluating its own Visibility component and the inherited visibility from its parents. Do not directly set this component, it is managed by the engine.

| Member | Description |
| -- | -- |
| `InheritedVisibility(bool IsVisible = false)` | Weather an entity is visible or not, after evaluating its own Visibility component and the inherited visibility from its parents. Do not directly set this component, it is managed by the engine. |
| `bool IsVisible { get; set; }` |  |

## Orthographic {#orthographic}

```csharp
public readonly record struct Orthographic
```

Used to implement .NET 11 union requirements. Use this type when pattern matching using C#'s built-in switch statement

| Member | Description |
| -- | -- |
| `Orthographic(OrthographicProjection Value)` | Used to implement .NET 11 union requirements. Use this type when pattern matching using C#'s built-in switch statement. |
| `OrthographicProjection Value { get; init; }` |  |

## OrthographicProjection {#orthographicprojection}

```csharp
public record OrthographicProjection : IProjection
```

Everything has the same size at any distance, such as for a map or an isometric game.

| Member | Description |
| -- | -- |
| `float Height { get; set; }` | How much of the world is visible from top to bottom, in world units. Changing it zooms, as moving the camera closer makes no difference. |
| `float AspectRatio { get; }` | Updated by the renderer before each frame. |
| `float NearPlane { get; set; }` | Nothing closer to the camera than this is visible. The camera still has to be in front of what it looks at. |
| `float FarPlane { get; set; }` | Nothing further away from the camera than this is visible. |
| `Matrix4x4 GetProjectionMatrix()` | Calculates the projection matrix for the projection. The depth is 1 at the near plane and 0 at the far plane. Floats are the most precise close to 0, which makes up for most of the depth range being used up close to the camera. |

## Perspective {#perspective}

```csharp
public readonly record struct Perspective
```

Used to implement .NET 11 union requirements. Use this type when pattern matching using C#'s built-in switch statement

| Member | Description |
| -- | -- |
| `Perspective(PerspectiveProjection Value)` | Used to implement .NET 11 union requirements. Use this type when pattern matching using C#'s built-in switch statement. |
| `PerspectiveProjection Value { get; init; }` |  |

## PerspectiveProjection {#perspectiveprojection}

```csharp
public record PerspectiveProjection : IProjection
```

| Member | Description |
| -- | -- |
| `float FieldOfView { get; set; }` | The vertical field of view (FOV) in radians. |
| `float AspectRatio { get; }` | Updated by the renderer before each frame. |
| `float NearPlane { get; set; }` | The distance from the camera in world units of the viewing frustum’s near plane. |
| `float FarPlane { get; set; }` | The distance from the camera in world units of the viewing frustum’s far plane. |
| `Matrix4x4 GetProjectionMatrix()` | Calculates the projection matrix for the projection. The depth is 1 at the near plane and 0 at the far plane. Floats are the most precise close to 0, which makes up for most of the depth range being used up close to the camera. |

## Projection {#projection}

```csharp
public class Projection : IProjection, Projection.IUnionMembers
```

Component that defines how to compute a Camera’s projection matrix.

| Member | Description |
| -- | -- |
| `int Index { get; }` | The zero-based index of the case held by the discriminated union. |
| `PerspectiveProjection AsPerspective { get; }` | The Perspective value, if present. Throws InvalidOperationException if the Projection does not hold a Perspective. |
| `PerspectiveProjection? AsPerspectiveOrDefault { get; }` | The Perspective value, if present. Otherwise default(global::Nebula.Components.PerspectiveProjection). |
| `OrthographicProjection AsOrthographic { get; }` | The Orthographic value, if present. Throws InvalidOperationException if the Projection does not hold a Orthographic. |
| `OrthographicProjection? AsOrthographicOrDefault { get; }` | The Orthographic value, if present. Otherwise default(global::Nebula.Components.OrthographicProjection). |
| `bool IsPerspective { get; }` | True if the Projection holds a Perspective, false otherwise. |
| `bool IsOrthographic { get; }` | True if the Projection holds a Orthographic, false otherwise. |
| `Matrix4x4 GetProjectionMatrix()` | Calculates the projection matrix for the projection. The depth is 1 at the near plane and 0 at the far plane. Floats are the most precise close to 0, which makes up for most of the depth range being used up close to the camera. |
| `static bool operator Equality(Projection left, Projection right)` |  |
| `static bool operator Inequality(Projection left, Projection right)` |  |
| `static bool operator Equality(Projection left, PerspectiveProjection right)` | Compares a Projection with a [`PerspectiveProjection`](/nebula/api/components/#perspectiveprojection) for equality using `Object.Equals` on the underlying value. |
| `static bool operator Equality(PerspectiveProjection left, Projection right)` | Compares a [`PerspectiveProjection`](/nebula/api/components/#perspectiveprojection) with a Projection for equality using `Object.Equals` on the underlying value. |
| `static bool operator Inequality(Projection left, PerspectiveProjection right)` | Compares a Projection with a [`PerspectiveProjection`](/nebula/api/components/#perspectiveprojection) for inequality using `Object.Equals` on the underlying value. |
| `static bool operator Inequality(PerspectiveProjection left, Projection right)` | Compares a [`PerspectiveProjection`](/nebula/api/components/#perspectiveprojection) with a Projection for inequality using `Object.Equals` on the underlying value. |
| `static bool operator Equality(Projection left, OrthographicProjection right)` | Compares a Projection with a [`OrthographicProjection`](/nebula/api/components/#orthographicprojection) for equality using `Object.Equals` on the underlying value. |
| `static bool operator Equality(OrthographicProjection left, Projection right)` | Compares a [`OrthographicProjection`](/nebula/api/components/#orthographicprojection) with a Projection for equality using `Object.Equals` on the underlying value. |
| `static bool operator Inequality(Projection left, OrthographicProjection right)` | Compares a Projection with a [`OrthographicProjection`](/nebula/api/components/#orthographicprojection) for inequality using `Object.Equals` on the underlying value. |
| `static bool operator Inequality(OrthographicProjection left, Projection right)` | Compares a [`OrthographicProjection`](/nebula/api/components/#orthographicprojection) with a Projection for inequality using `Object.Equals` on the underlying value. |
| `static Projection Perspective(PerspectiveProjection value)` | A static function that creates a Projection that holds a Perspective. |
| `static Projection Orthographic(OrthographicProjection value)` | A static function that creates a Projection that holds a Orthographic. |
| `PerspectiveProjection AsPerspectiveOr(PerspectiveProjection defaultValue)` | Returns the Perspective value, if present. Otherwise returns `defaultValue`. `defaultValue`: The default value to return if the Projection does not hold a Perspective. |
| `PerspectiveProjection AsPerspectiveOr(Func<PerspectiveProjection> defaultValueFactory)` | Returns the Perspective value, if present. Otherwise returns the result of invoking `defaultValueFactory`. `defaultValueFactory`: Provides the default value to return if the Projection does not hold a Perspective. |
| `ValueTask<PerspectiveProjection> AsPerspectiveOr(Func<Task<PerspectiveProjection>> defaultValueFactory)` | Returns a ValueTask wrapping the Perspective value, if present. Otherwise returns the result of invoking `defaultValueFactory`. `defaultValueFactory`: Provides the default value to return if the Projection does not hold a Perspective. |
| `OrthographicProjection AsOrthographicOr(OrthographicProjection defaultValue)` | Returns the Orthographic value, if present. Otherwise returns `defaultValue`. `defaultValue`: The default value to return if the Projection does not hold a Orthographic. |
| `OrthographicProjection AsOrthographicOr(Func<OrthographicProjection> defaultValueFactory)` | Returns the Orthographic value, if present. Otherwise returns the result of invoking `defaultValueFactory`. `defaultValueFactory`: Provides the default value to return if the Projection does not hold a Orthographic. |
| `ValueTask<OrthographicProjection> AsOrthographicOr(Func<Task<OrthographicProjection>> defaultValueFactory)` | Returns a ValueTask wrapping the Orthographic value, if present. Otherwise returns the result of invoking `defaultValueFactory`. `defaultValueFactory`: Provides the default value to return if the Projection does not hold a Orthographic. |
| `void Match(Action<PerspectiveProjection>? Perspective = null, Action<OrthographicProjection>? Orthographic = null, Action? _ = null)` | Invokes the corresponding function with the underlying value held by the Projection. Throws `MatchFailureException` if no handler or default handler is provided for the active case. |
| `TRet_? Match<TRet_>(Func<PerspectiveProjection, TRet_>? Perspective = null, Func<OrthographicProjection, TRet_>? Orthographic = null, Func<TRet_>? _ = null)` | Invokes the corresponding function with the underlying value held by the Projection and returns the result. Throws `MatchFailureException` if no handler or default handler is provided for the active case. |
| `void IfPerspective(Action<PerspectiveProjection> handlePerspective)` | If the Projection holds a Perspective, invokes the `handlePerspective` function with the global::Nebula.Components.PerspectiveProjection value, otherwise does nothing. `handlePerspective`: Function to be invoked with the global::Nebula.Components.PerspectiveProjection value, if it exists. |
| `void IfPerspectiveElse(Action<PerspectiveProjection> handlePerspective, Action orElse)` | If the Projection holds a Perspective, invokes the `handlePerspective` function with the global::Nebula.Components.PerspectiveProjection value, otherwise invokes `orElse`. `handlePerspective`: Function to be invoked with the Perspective value, if it exists. `orElse`: Function to be invoked if the Projection does not hold a Perspective. |
| `TRet_? IfPerspectiveElse<TRet_>(Func<PerspectiveProjection, TRet_> handlePerspective, TRet_? elseValue)` | If the Projection holds a Perspective, returns the result of invoking the `handlePerspective` function with the global::Nebula.Components.PerspectiveProjection value, otherwise returns `elseValue`. `handlePerspective`: Function to be invoked with the Perspective value, if it exists. `elseValue`: Value to be returned if the Projection does not hold a Perspective. |
| `TRet_? IfPerspectiveElse<TRet_>(Func<PerspectiveProjection, TRet_> handlePerspective, Func<TRet_> elseFunc)` | If the Projection holds a Perspective, returns the result of invoking the `handlePerspective` function with the global::Nebula.Components.PerspectiveProjection value, otherwise returns the result of invoking `elseFunc`. `handlePerspective`: Function to be invoked with the Perspective value, if it exists. `elseFunc`: Produces the value to be returned if the Projection does not hold a Perspective. |
| `void IfOrthographic(Action<OrthographicProjection> handleOrthographic)` | If the Projection holds a Orthographic, invokes the `handleOrthographic` function with the global::Nebula.Components.OrthographicProjection value, otherwise does nothing. `handleOrthographic`: Function to be invoked with the global::Nebula.Components.OrthographicProjection value, if it exists. |
| `void IfOrthographicElse(Action<OrthographicProjection> handleOrthographic, Action orElse)` | If the Projection holds a Orthographic, invokes the `handleOrthographic` function with the global::Nebula.Components.OrthographicProjection value, otherwise invokes `orElse`. `handleOrthographic`: Function to be invoked with the Orthographic value, if it exists. `orElse`: Function to be invoked if the Projection does not hold a Orthographic. |
| `TRet_? IfOrthographicElse<TRet_>(Func<OrthographicProjection, TRet_> handleOrthographic, TRet_? elseValue)` | If the Projection holds a Orthographic, returns the result of invoking the `handleOrthographic` function with the global::Nebula.Components.OrthographicProjection value, otherwise returns `elseValue`. `handleOrthographic`: Function to be invoked with the Orthographic value, if it exists. `elseValue`: Value to be returned if the Projection does not hold a Orthographic. |
| `TRet_? IfOrthographicElse<TRet_>(Func<OrthographicProjection, TRet_> handleOrthographic, Func<TRet_> elseFunc)` | If the Projection holds a Orthographic, returns the result of invoking the `handleOrthographic` function with the global::Nebula.Components.OrthographicProjection value, otherwise returns the result of invoking `elseFunc`. `handleOrthographic`: Function to be invoked with the Orthographic value, if it exists. `elseFunc`: Produces the value to be returned if the Projection does not hold a Orthographic. |
| `ValueTask IfPerspective(Func<PerspectiveProjection, Task> PerspectiveHandler)` | If the Projection holds a Perspective, invokes the `PerspectiveHandler` function with the global::Nebula.Components.PerspectiveProjection value, otherwise does nothing. `PerspectiveHandler`: Function to be invoked with the global::Nebula.Components.PerspectiveProjection value, if it exists. |
| `Task IfPerspectiveElse(Func<PerspectiveProjection, Task> PerspectiveHandler, Func<Task> elseF)` | If the Projection holds a Perspective, invokes the `PerspectiveHandler` function with the global::Nebula.Components.PerspectiveProjection value, otherwise invokes `orElse`. `PerspectiveHandler`: Function to be invoked with the Perspective value, if it exists. `orElse`: Function to be invoked if the Projection does not hold a Perspective. |
| `ValueTask<TRet_> IfPerspectiveElse<TRet_>(Func<PerspectiveProjection, Task<TRet_>> PerspectiveHandler, TRet_? elseValue)` | If the Projection holds a Perspective, returns the result of invoking the `PerspectiveHandler` function with the global::Nebula.Components.PerspectiveProjection value, otherwise returns `elseValue` wrapped in a ValueTask. `PerspectiveHandler`: Function to be invoked with the Perspective value, if it exists. `elseValue`: Value to be returned if the Projection does not hold a Perspective. |
| `Task<TRet_> IfPerspectiveElse<TRet_>(Func<PerspectiveProjection, Task<TRet_>> PerspectiveHandler, Func<Task<TRet_>> elseFunc)` | If the Projection holds a Perspective, returns the result of invoking the `PerspectiveHandler` function with the global::Nebula.Components.PerspectiveProjection value, otherwise returns the result of invoking `elseFunc`. `PerspectiveHandler`: Function to be invoked with the Perspective value, if it exists. `elseFunc`: Produces the value to be returned if the Projection does not hold a Perspective. |
| `ValueTask IfOrthographic(Func<OrthographicProjection, Task> OrthographicHandler)` | If the Projection holds a Orthographic, invokes the `OrthographicHandler` function with the global::Nebula.Components.OrthographicProjection value, otherwise does nothing. `OrthographicHandler`: Function to be invoked with the global::Nebula.Components.OrthographicProjection value, if it exists. |
| `Task IfOrthographicElse(Func<OrthographicProjection, Task> OrthographicHandler, Func<Task> elseF)` | If the Projection holds a Orthographic, invokes the `OrthographicHandler` function with the global::Nebula.Components.OrthographicProjection value, otherwise invokes `orElse`. `OrthographicHandler`: Function to be invoked with the Orthographic value, if it exists. `orElse`: Function to be invoked if the Projection does not hold a Orthographic. |
| `ValueTask<TRet_> IfOrthographicElse<TRet_>(Func<OrthographicProjection, Task<TRet_>> OrthographicHandler, TRet_? elseValue)` | If the Projection holds a Orthographic, returns the result of invoking the `OrthographicHandler` function with the global::Nebula.Components.OrthographicProjection value, otherwise returns `elseValue` wrapped in a ValueTask. `OrthographicHandler`: Function to be invoked with the Orthographic value, if it exists. `elseValue`: Value to be returned if the Projection does not hold a Orthographic. |
| `Task<TRet_> IfOrthographicElse<TRet_>(Func<OrthographicProjection, Task<TRet_>> OrthographicHandler, Func<Task<TRet_>> elseFunc)` | If the Projection holds a Orthographic, returns the result of invoking the `OrthographicHandler` function with the global::Nebula.Components.OrthographicProjection value, otherwise returns the result of invoking `elseFunc`. `OrthographicHandler`: Function to be invoked with the Orthographic value, if it exists. `elseFunc`: Produces the value to be returned if the Projection does not hold a Orthographic. |
| `implicit operator Projection(PerspectiveProjection value)` | Converts a global::Nebula.Components.PerspectiveProjection to a Projection that holds a Perspective. |
| `implicit operator Projection(OrthographicProjection value)` | Converts a global::Nebula.Components.OrthographicProjection to a Projection that holds a Orthographic. |

## Projection.IUnionMembers {#projection-iunionmembers}

```csharp
public interface Projection.IUnionMembers
```

| Member | Description |
| -- | -- |
| `object Value { get; }` | Returns the underlying value of the union as an `Object`?. Value types will be boxed. |
| `bool HasValue { get; }` | Always returns true. SumSharp unions are always considered non-null, even if the active case is empty. |
| `static Projection Create(Perspective value)` | Creates a [`Projection`](/nebula/api/components/#projection) that holds a value of type [`PerspectiveProjection`](/nebula/api/components/#perspectiveprojection) by invoking the [`Projection.Perspective`](/nebula/api/components/#projection) case constructor with `value`.Value This function exists to satisfy the compiler's requirements for .NET 11 union types. |
| `bool TryGetValue(out Perspective value)` | Attempts to get a value of type `` from the union. Returns true if the union holds a Perspective. Returns false otherwise. `value`: An out parameter that will be set to the underlying value, if present. |
| `static Projection Create(Orthographic value)` | Creates a [`Projection`](/nebula/api/components/#projection) that holds a value of type [`OrthographicProjection`](/nebula/api/components/#orthographicprojection) by invoking the [`Projection.Orthographic`](/nebula/api/components/#projection) case constructor with `value`.Value This function exists to satisfy the compiler's requirements for .NET 11 union types. |
| `bool TryGetValue(out Orthographic value)` | Attempts to get a value of type `` from the union. Returns true if the union holds a Orthographic. Returns false otherwise. `value`: An out parameter that will be set to the underlying value, if present. |

## RequiredComponents {#requiredcomponents}

```csharp
public static class RequiredComponents
```

Adds the components that others can't work without, so that they don't have to be repeated for every entity.

This uses the events of the world, which come after every new component is initialized. Adding something to an entity moves all of its components, so one that did this while it's initialized would make the others lose what they set.

| Member | Description |
| -- | -- |
| `void Require<T, TRequired>(this World world)` | From now on, everything with a `T` also gets a `TRequired` if it doesn't have one. What that one requires is added as well. |
| `void Require<T, TRequired>(this World world, Func<TRequired> create)` | `create`: What it starts as. If others require the same component, the first one that was registered is used. |

## Time {#time}

```csharp
public class Time
```

How long frames take, and how long the app has been running. Components can use it as a uniform.

| Member | Description |
| -- | -- |
| `long Ticks { get; }` | The time in milliseconds. |
| `float DeltaTime { get; }` | The time in seconds since the last frame, limited so a long pause doesn't make everything jump. |
| `float AverageFrameTime { get; }` | How long frames really take in seconds, averaged so it can be read. |
| `float FramesPerSecond { get; }` |  |
| `void Update(long ticks, float deltaTime, float frameTime)` |  |

## Transform2D {#transform2d}

```csharp
public record struct Transform2D
```

Represents a 2D transform with translation, rotation, and scale.

| Member | Description |
| -- | -- |
| `Transform2D(Vector2 Translation, Quaternion Rotation, Vector2 Scale)` | Represents a 2D transform with translation, rotation, and scale. |
| `Transform2D()` |  |
| `Vector2 Translation { get; set; }` |  |
| `Quaternion Rotation { get; set; }` |  |
| `Vector2 Scale { get; set; }` |  |
| `static Transform2D Identity { get; }` |  |
| `Matrix4x4 GetModelMatrix()` |  |
| `Transform2D MultiplyTransform(Transform2D transform)` |  |
| `Vector2 TransformPoint(Vector2 point)` |  |

## Transform3D {#transform3d}

```csharp
public record struct Transform3D : IDebugComponent, ISerializableComponent
```

Represents a 3D transform with translation, rotation, and scale.

| Member | Description |
| -- | -- |
| `Transform3D(Vector3 Translation, Quaternion Rotation, Vector3 Scale)` | Represents a 3D transform with translation, rotation, and scale. |
| `Transform3D()` |  |
| `Vector3 Translation { get; set; }` |  |
| `Quaternion Rotation { get; set; }` |  |
| `Vector3 Scale { get; set; }` |  |
| `static Transform3D Identity { get; }` |  |
| `Vector3 Back { get; }` |  |
| `Vector3 Forward { get; }` |  |
| `ReadOnlySpan<byte> SerializableName { get; }` |  |
| `Matrix4x4 GetModelMatrix()` |  |
| `Transform3D MultiplyTransform(Transform3D transform)` |  |
| `Vector3 TransformPoint(Vector3 point)` |  |
| `void RenderDebug(Entity entity)` |  |
| `void Serialize(Utf8JsonWriter writer)` |  |
| `static void Deserialize(ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer)` |  |

## TransformExtensions {#transformextensions}

```csharp
public static class TransformExtensions
```

Changes a single part of a transform.

| Member | Description |
| -- | -- |
| `Transform3D WithTranslation(this Transform3D transform, Vector3 translation)` |  |
| `Transform2D WithTranslation(this Transform2D transform, Vector2 translation)` |  |
| `Transform3D WithRotation(this Transform3D transform, Quaternion rotation)` |  |
| `Transform2D WithRotation(this Transform2D transform, Quaternion rotation)` |  |
| `Transform3D WithScale(this Transform3D transform, Vector3 scale)` |  |
| `Transform2D WithScale(this Transform2D transform, Vector2 scale)` |  |
| `Transform3D WithScale(this Transform3D transform, float scale)` |  |
| `Transform2D WithScale(this Transform2D transform, float scale)` |  |

## ViewVisibility {#viewvisibility}

```csharp
public record struct ViewVisibility
```

Algorithmically-computed indication of whether an entity is visible and should be extracted for rendering.

| Member | Description |
| -- | -- |
| `ViewVisibility(bool IsVisible = false)` | Algorithmically-computed indication of whether an entity is visible and should be extracted for rendering. |
| `bool IsVisible { get; set; }` |  |

## Visibility {#visibility}

```csharp
public record struct Visibility : IDebugComponent, ISerializableComponent
```

Sets if an entity is visible or hidden. Propagates down the hierarchy.

| Member | Description |
| -- | -- |
| `Visibility()` |  |
| `ReadOnlySpan<byte> SerializableName { get; }` |  |
| `static Visibility Inherited { get; }` | An entity with Inherited visibility will inherit the visibility of its ChildOf parent entity. |
| `static Visibility Visible { get; }` | An entity with visible visibility will always be rendered, no matter the visibility of its parents. |
| `static Visibility Hidden { get; }` | An entity with hidden visibility will not be rendered, no matter the visibility of its parents. |
| `void ToggleInheritedVisible()` | Toggles between inherited and visible states. If the current state is hidden, it will remain hidden. |
| `void ToggleInheritedHidden()` | Toggles between inherited and hidden states. If the current state is visible, it will remain visible. |
| `void ToggleVisibleHidden()` | Toggles between visible and hidden states. If the current state is inherited, it will remain inherited. |
| `void RenderDebug(Entity entity)` |  |
| `void Serialize(Utf8JsonWriter writer)` |  |
| `static void Deserialize(ref Utf8JsonReader reader, Entity entity, CommandBuffer commandBuffer)` |  |
