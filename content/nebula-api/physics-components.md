+++
title = 'Nebula.Physics.Components'
url = '/nebula/api/physics-components/'
summary = '''[`CharacterController`](/nebula/api/physics-components/#charactercontroller), [`PhysicsBody`](/nebula/api/physics-components/#physicsbody), [`Vehicle`](/nebula/api/physics-components/#vehicle), [`VehicleWheel`](/nebula/api/physics-components/#vehiclewheel)'''
+++

## CharacterController {#charactercontroller}

```csharp
public struct CharacterController
```

Moves an entity like a person: it walks into the direction it's told to, slides along walls, climbs stairs, and falls. The transform is where its feet are.

This has no controls, use something like [`FirstPersonController`](/nebula/api/components-camera/#firstpersoncontroller) for that.

| Member | Description |
| -- | -- |
| `CharacterController(float height, float radius)` | Moves an entity like a person: it walks into the direction it's told to, slides along walls, climbs stairs, and falls. The transform is where its feet are. This has no controls, use something like [`FirstPersonController`](/nebula/api/components-camera/#firstpersoncontroller) for that. |
| `CharacterController()` |  |
| `Vector3 TargetVelocity` | Where to go and how fast, in units per second. It keeps going until this is set to something else. |
| `float JumpSpeed` | How fast it goes up at the start of a jump, in units per second. |
| `bool IsOnGround { get; }` |  |
| `void Init(Entity self)` |  |
| `void Jump()` | Jumps in the next physics step, if it's standing on something then. |
| `void Teleport(Vector3 position)` | Moves to a position right away, without anything in between. |
| `void Update(Entity self, ref Transform3D transform)` |  |
| `void Destroy()` |  |

## PhysicsBody {#physicsbody}

```csharp
public struct PhysicsBody
```

Lets an entity collide with others. Its size only depends on the shape, and not on the scale of the transform.

| Member | Description |
| -- | -- |
| `PhysicsBody(PhysicsShape shape, BodyType type)` | Lets an entity collide with others. Its size only depends on the shape, and not on the scale of the transform. |
| `BodyType Type { get; }` |  |
| `float? Mass { get; init; }` | How heavy it is in kilograms, by default it depends on the size of its shape. |
| `bool IsTrigger { get; init; }` | Whether others go through it, and it only sends [`TriggerEntered`](/nebula/api/physics/#triggerentered) and [`TriggerExited`](/nebula/api/physics/#triggerexited). Triggers don't notice each other or static bodies. |
| `bool IsFast { get; init; }` | Whether it also hits what is between where it is in two steps, as small and fast bodies go through thin ones otherwise. The ground is one of those, as it's only a surface. Takes longer to simulate. |
| `float Friction { get; set; }` | How hard it is to slide over it, usually from 0 to 1. The one of what it touches matters just as much. The default is quite slippery, roads need something like 1 for tyres to have grip. |
| `float Bounciness { get; set; }` | How much of its speed is left after it hits something, from 0 to 1. The higher one of the two bodies is used. |
| `Vector3 Velocity { get; set; }` | How fast it moves, in units per second. Changing it also wakes it up. This can only be used once the body was added to an entity. |
| `Vector3 AngularVelocity { get; set; }` | The axis that it turns around, which is as long as it's fast in radians per second. This can only be used once the body was added to an entity. |
| `bool IsAwake { get; }` | Whether it's simulated. Bodies fall asleep after they haven't moved for a while. |
| `void Init(Entity self)` |  |
| `ValueTuple<Vector3, Quaternion> GetPose()` | Gets where it is in the current frame. The transform is only moved there after the app was updated. |
| `void Teleport(Vector3 position, Quaternion rotation)` | Moves to a position right away and stops, without anything in between. Only for dynamic bodies. |
| `void Destroy()` |  |

## Vehicle {#vehicle}

```csharp
public struct Vehicle
```

Makes a [`PhysicsBody`](/nebula/api/physics-components/#physicsbody) drive on wheels. The entity needs to have a dynamic body before this is added.

This has no controls, set [`Vehicle.Throttle`](/nebula/api/physics-components/#vehicle) and the others from the keyboard or whatever else should drive it. Wheels can only be seen if the entity has children with a [`VehicleWheel`](/nebula/api/physics-components/#vehiclewheel).

How much grip the wheels have also depends on what they drive on. Bodies are quite slippery by default, so set the [`PhysicsBody.Friction`](/nebula/api/physics-components/#physicsbody) of a road to about 1.

| Member | Description |
| -- | -- |
| `Vehicle(VehicleSettings settings)` | Makes a [`PhysicsBody`](/nebula/api/physics-components/#physicsbody) drive on wheels. The entity needs to have a dynamic body before this is added. This has no controls, set [`Vehicle.Throttle`](/nebula/api/physics-components/#vehicle) and the others from the keyboard or whatever else should drive it. Wheels can only be seen if the entity has children with a [`VehicleWheel`](/nebula/api/physics-components/#vehiclewheel). How much grip the wheels have also depends on what they drive on. Bodies are quite slippery by default, so set the [`PhysicsBody.Friction`](/nebula/api/physics-components/#physicsbody) of a road to about 1. |
| `float Throttle` | From -1 to 1. This brakes first when it's going the other way, and then goes backwards if it's negative. |
| `float Steering` | From -1 (left) to 1 (right). |
| `float Brake` | From 0 to 1. |
| `float HandBrake` | From 0 to 1. Only for axles with [`VehicleAxle.HasHandBrake`](/nebula/api/physics/#vehicleaxle). |
| `float Speed { get; }` | How fast it goes in the direction of its front in units per second, which is negative when going backwards. |
| `float EngineRpm { get; }` | How fast the engine turns, in rotations per minute. |
| `int Gear { get; }` | Counts from 1, -1 is the reverse gear and 0 is neutral. |
| `float WheelSlip { get; }` | How fast the wheel that slides the most does so over the ground, in units per second. This is close to 0 while they roll, and goes up when they spin, are blocked by a brake or slide to the side. |
| `void Init(Entity self)` |  |
| `void Update(Entity self)` |  |
| `void Destroy()` |  |

## VehicleWheel {#vehiclewheel}

```csharp
public readonly record struct VehicleWheel
```

Add this to a child of a [`Vehicle`](/nebula/api/physics-components/#vehicle) to have it move, steer and spin like one of its wheels. Models should be centered, with the axle along the X axis.

| Member | Description |
| -- | -- |
| `VehicleWheel(int Index)` | Add this to a child of a [`Vehicle`](/nebula/api/physics-components/#vehicle) to have it move, steer and spin like one of its wheels. Models should be centered, with the axle along the X axis. `Index`: Counts from the first axle, for each the left wheel comes before the right one. |
| `int Index { get; init; }` | Counts from the first axle, for each the left wheel comes before the right one. |
