+++
title = 'Nebula.Physics'
url = '/nebula/api/physics/'
summary = '''[`BodyType`](/nebula/api/physics/#bodytype), [`CollisionEnded`](/nebula/api/physics/#collisionended), [`CollisionStarted`](/nebula/api/physics/#collisionstarted), [`PhysicsJoint`](/nebula/api/physics/#physicsjoint), [`PhysicsShape`](/nebula/api/physics/#physicsshape), [`PhysicsWorld`](/nebula/api/physics/#physicsworld), [`RayHit`](/nebula/api/physics/#rayhit), [`TriggerEntered`](/nebula/api/physics/#triggerentered), [`TriggerExited`](/nebula/api/physics/#triggerexited), [`VehicleAxle`](/nebula/api/physics/#vehicleaxle), [`VehicleSettings`](/nebula/api/physics/#vehiclesettings)'''
+++

## BodyType {#bodytype}

```csharp
public enum BodyType
```

Who moves a body. Only dynamic ones fall and can be pushed, the others only move when your game moves them.

| Value | Description |
| -- | -- |
| `Static` | Doesn't move, such as the ground or a wall. It can still be put somewhere else by changing its transform. |
| `Dynamic` | Is moved by physics, which also moves its transform. |
| `Kinematic` | Follows its transform, and pushes whatever is in the way. Nothing can stop it, such as a door or a lift. |

## CollisionEnded {#collisionended}

```csharp
public readonly record struct CollisionEnded : IPairEvent<CollisionEnded>
```

Two entities don't touch each other anymore, or one of them was deleted.

| Member | Description |
| -- | -- |
| `CollisionEnded(Entity Self, Entity Other)` | Two entities don't touch each other anymore, or one of them was deleted. |
| `Entity Self { get; init; }` |  |
| `Entity Other { get; init; }` |  |
| `CollisionEnded Swap()` | Gets the same event from the side of the other entity. |

## CollisionStarted {#collisionstarted}

```csharp
public readonly record struct CollisionStarted : IPairEvent<CollisionStarted>
```

Two entities started to touch each other. This is sent once until they let go, no matter in how many places they touch.

| Member | Description |
| -- | -- |
| `CollisionStarted(Entity Self, Entity Other, Vector3 Position, Vector3 Normal, float ImpactSpeed)` | Two entities started to touch each other. This is sent once until they let go, no matter in how many places they touch. `Position`: Where they touch, in the world. `Normal`: The direction in which `Self` is pushed away from the other. `ImpactSpeed`: How fast they moved towards each other, in units per second. Sliding along doesn't count. |
| `Entity Self { get; init; }` |  |
| `Entity Other { get; init; }` |  |
| `Vector3 Position { get; init; }` | Where they touch, in the world. |
| `Vector3 Normal { get; init; }` | The direction in which `Self` is pushed away from the other. |
| `float ImpactSpeed { get; init; }` | How fast they moved towards each other, in units per second. Sliding along doesn't count. |
| `CollisionStarted Swap()` | Gets the same event from the side of the other entity. |

## PhysicsJoint {#physicsjoint}

```csharp
public sealed class PhysicsJoint
```

Holds two bodies together. It's removed when it's disposed or one of its entities is deleted.

| Member | Description |
| -- | -- |
| `void Dispose()` | Removes the joint, and lets go of both bodies. |

## PhysicsShape {#physicsshape}

```csharp
public sealed class PhysicsShape
```

The shape of a body. Any number of bodies can use the same one, and they keep what they need of it when it's disposed.

| Member | Description |
| -- | -- |
| `static PhysicsShape CreateBox(Vector3 size, float edgeRadius = 0.05f)` | `edgeRadius`: How round the edges are. Rounded ones are faster and don't catch on each other as much. It's smaller for boxes that are too thin for it. |
| `static PhysicsShape CreateSphere(float radius)` |  |
| `static PhysicsShape CreateCylinder(float height, float radius)` | Creates a cylinder that stands upright. |
| `static PhysicsShape CreateCapsule(float height, float radius)` | Creates a cylinder with round ends that stands upright. `height`: From one end to the other, including the round parts. |
| `static PhysicsShape CreateMesh(ReadOnlySpan<Vector3> positions, ReadOnlySpan<uint> indices)` | Creates a shape that follows the triangles exactly. Can only be used for static bodies. |
| `static PhysicsShape CreateHeightField(Span<float> heights, int side, float spacing)` | Creates a square of terrain, which is a lot smaller than a mesh. Can only be used for static bodies. `heights`: The rows of heights one after the other, first along X and then along Z. `side`: The number of heights along each side. `spacing`: The distance between two heights. |
| `static PhysicsShape Combine(params ReadOnlySpan<PhysicsShape> shapes)` | Creates one shape out of several. Use [`PhysicsShape.WithOffset`](/nebula/api/physics/#physicsshape) to put them where they belong. |
| `PhysicsShape WithOffset(Vector3 offset, Quaternion? rotation = default)` | Gets the same shape in another place of the body. |
| `PhysicsShape WithCenterOfMassOffset(Vector3 offset)` | Gets the same shape with its weight somewhere else. A low one makes it harder to knock over. |
| `void Dispose()` |  |

## PhysicsWorld {#physicsworld}

```csharp
public sealed class PhysicsWorld
```

The physics simulation and everything it needs to run. It always moves in steps of the same length, before the app is updated.

| Member | Description |
| -- | -- |
| `bool CastRay(Vector3 origin, Vector3 direction, float maxDistance, out RayHit hit)` | Finds the first body in a direction. Triggers are ignored. `direction`: Can have any length. Returns: False if there is nothing. |
| `PhysicsJoint AddPointJoint(Entity a, Entity b, Vector3 position)` | Holds two bodies together at a position in the world, around which both can turn. |
| `PhysicsJoint AddDistanceJoint(Entity a, Entity b, Vector3 pointOnA, Vector3 pointOnB, float maxDistance, float minDistance = 0f)` | Keeps a point of one body at a distance from a point of another, like a rope between them. `pointOnA`: Where it's attached, as a position in the world. `pointOnB`: Where it's attached, as a position in the world. |
| `void Dispose()` |  |

## RayHit {#rayhit}

```csharp
public readonly record struct RayHit
```

What a ray has hit, see [`PhysicsWorld.CastRay`](/nebula/api/physics/#physicsworld).

| Member | Description |
| -- | -- |
| `RayHit(Entity Entity, Vector3 Position, Vector3 Normal, float Distance)` | What a ray has hit, see [`PhysicsWorld.CastRay`](/nebula/api/physics/#physicsworld). `Normal`: Points away from the surface that was hit. `Distance`: How far away it is from where the ray starts. |
| `Entity Entity { get; init; }` |  |
| `Vector3 Position { get; init; }` |  |
| `Vector3 Normal { get; init; }` | Points away from the surface that was hit. |
| `float Distance { get; init; }` | How far away it is from where the ray starts. |

## TriggerEntered {#triggerentered}

```csharp
public readonly record struct TriggerEntered : IPairEvent<TriggerEntered>
```

Something is now inside of a trigger, see [`PhysicsBody.IsTrigger`](/nebula/api/physics-components/#physicsbody).

| Member | Description |
| -- | -- |
| `TriggerEntered(Entity Self, Entity Other)` | Something is now inside of a trigger, see [`PhysicsBody.IsTrigger`](/nebula/api/physics-components/#physicsbody). `Self`: The trigger, unless the events are read for a component of the other one. |
| `Entity Self { get; init; }` | The trigger, unless the events are read for a component of the other one. |
| `Entity Other { get; init; }` |  |
| `TriggerEntered Swap()` | Gets the same event from the side of the other entity. |

## TriggerExited {#triggerexited}

```csharp
public readonly record struct TriggerExited : IPairEvent<TriggerExited>
```

Something isn't inside of a trigger anymore, or one of them was deleted.

| Member | Description |
| -- | -- |
| `TriggerExited(Entity Self, Entity Other)` | Something isn't inside of a trigger anymore, or one of them was deleted. `Self`: The trigger, unless the events are read for a component of the other one. |
| `Entity Self { get; init; }` | The trigger, unless the events are read for a component of the other one. |
| `Entity Other { get; init; }` |  |
| `TriggerExited Swap()` | Gets the same event from the side of the other entity. |

## VehicleAxle {#vehicleaxle}

```csharp
public sealed record VehicleAxle
```

Two wheels of a vehicle, one at each side.

| Member | Description |
| -- | -- |
| `required Vector3 Position { get; init; }` | Where the suspension of the left wheel is attached, the other side is mirrored. The wheel hangs below this. |
| `float WheelRadius { get; init; }` |  |
| `float WheelWidth { get; init; }` |  |
| `float MaxSteerAngle { get; init; }` | How far the wheels turn to each side, in radians. This can be negative to turn the other way, such as at the back. |
| `bool IsDriven { get; init; }` | If the engine turns these wheels. |
| `bool HasHandBrake { get; init; }` |  |
| `float BrakeTorque { get; init; }` | For each wheel, in newton metres. |
| `float SuspensionMinLength { get; init; }` | How far below [`VehicleAxle.Position`](/nebula/api/physics/#vehicleaxle) the center of the wheel is when it's pushed all the way up. |
| `float SuspensionMaxLength { get; init; }` | How far below [`VehicleAxle.Position`](/nebula/api/physics/#vehicleaxle) the center of the wheel is when it's in the air. |
| `float SuspensionFrequency { get; init; }` | How stiff the suspension is, as how often it would bounce per second. |
| `float SuspensionDamping { get; init; }` | How fast it stops bouncing. It does so right away at 1, and never at 0. |
| `float AntiRollStiffness { get; init; }` | Keeps the vehicle from leaning in corners, in newtons per meter that one side is higher than the other. |

## VehicleSettings {#vehiclesettings}

```csharp
public sealed record VehicleSettings
```

Describes how a [`Vehicle`](/nebula/api/physics-components/#vehicle) drives. The front is along the Z axis.

| Member | Description |
| -- | -- |
| `required VehicleAxle[] Axles { get; init; }` |  |
| `float EngineTorque { get; init; }` | In newton metres. It's shared by all axles with [`VehicleAxle.IsDriven`](/nebula/api/physics/#vehicleaxle). |
| `float MaxEngineRpm { get; init; }` | Decides the top speed together with the size of the wheels, in rotations per minute. |
