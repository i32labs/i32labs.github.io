+++
title = 'Nebula.Components.Camera'
url = '/nebula/api/components-camera/'
summary = '''[`AttachedToCamera`](/nebula/api/components-camera/#attachedtocamera), [`Camera3D`](/nebula/api/components-camera/#camera3d), [`CameraController`](/nebula/api/components-camera/#cameracontroller), [`CameraKeys`](/nebula/api/components-camera/#camerakeys), [`FirstPersonController`](/nebula/api/components-camera/#firstpersoncontroller), [`FirstPersonKeys`](/nebula/api/components-camera/#firstpersonkeys)'''
+++

## AttachedToCamera {#attachedtocamera}

```csharp
public record struct AttachedToCamera
```

Keeps an entity at the same place on the screen, such as what a player holds in first person. A child of the camera only turns left and right with it, this also looks up and down.

| Member | Description |
| -- | -- |
| `AttachedToCamera(Entity Camera, Vector3 Position, Quaternion Rotation)` | Keeps an entity at the same place on the screen, such as what a player holds in first person. A child of the camera only turns left and right with it, this also looks up and down. `Camera`: Nothing moves once it's deleted. `Position`: To the right, up and back from where the camera is. `Rotation`: Without any, -Z points to where the camera looks. |
| `Entity Camera { get; set; }` | Nothing moves once it's deleted. |
| `Vector3 Position { get; set; }` | To the right, up and back from where the camera is. |
| `Quaternion Rotation { get; set; }` | Without any, -Z points to where the camera looks. |

## Camera3D {#camera3d}

```csharp
public struct Camera3D
```

What the world is seen from, together with the transform of the entity.

| Member | Description |
| -- | -- |
| `Camera3D(float yaw, float pitch, float distance = 0f)` |  |
| `float Yaw` | Yaw in radians. |
| `float Distance` | Distance from the target (0 for FPS, \>0 for Orbit/Third Person). |
| `Vector3 Offset` | Offset relative to the transform position (e.g., shoulder offset). |
| `float Pitch { get; set; }` | Pitch in radians. |
| `Vector3 GetPosition(in Transform3D transform)` | Gets where it looks from, which isn't always where its entity is. `transform`: The one of the same entity. |
| `ValueTuple<Vector3, Vector3> GetRay(in Transform3D transform, Projection projection, Vector2 position)` | Gets the line of everything that is at a position on the screen, such as for clicking on something. The origin is where it goes through the camera, which without perspective is a different place for each position. `transform`: The one of the same entity. `projection`: The one of the same entity. `position`: From (0, 0) at the top left to (1, 1) at the bottom right. |
| `Vector3 GetForwardDirection()` |  |
| `Vector3 GetUpDirection()` | Gets what is up on the screen. Unlike anything based on the forward direction, it also works when looking straight up or down. |
| `Quaternion GetRotation()` | Gets the rotation that turns -Z to where it looks, and Y to what is up on the screen. |

## CameraController {#cameracontroller}

```csharp
public struct CameraController
```

Moves a camera around with the mouse and keyboard, for looking at a scene. Use [`FirstPersonController`](/nebula/api/components-camera/#firstpersoncontroller) for a player.

| Member | Description |
| -- | -- |
| `CameraController(Vector3 center, float initialDistance = 10f)` | Moves a camera around with the mouse and keyboard, for looking at a scene. Use [`FirstPersonController`](/nebula/api/components-camera/#firstpersoncontroller) for a player. |
| `bool IsActive` | Whether it reacts to the mouse and keyboard, turn this off while they are used for something else. |
| `bool IsMouseActive` | Whether it reacts to the mouse, the keys still move it without. Turn this off while a UI uses the mouse. |
| `float OrbitSensitivity` |  |
| `float PanSensitivity` |  |
| `float ZoomSensitivity` |  |
| `float MoveSpeed` |  |
| `float FastMoveMultiplier` |  |
| `float SlowMoveMultiplier` |  |
| `float MinDistance` |  |
| `float MaxDistance` |  |
| `CameraKeys Keys` |  |
| `void Init(Entity self)` |  |
| `void Update(Entity self, Time uniform, ref Transform3D transform, ref Camera3D camera)` |  |
| `void Move(Vector3 offset)` | Moves along with something, on top of what the keys do. |

## CameraKeys {#camerakeys}

```csharp
public record struct CameraKeys
```

The controls of a [`CameraController`](/nebula/api/components-camera/#cameracontroller). Zooming always uses the mouse wheel.

| Member | Description |
| -- | -- |
| `CameraKeys()` | The controls of a [`CameraController`](/nebula/api/components-camera/#cameracontroller). Zooming always uses the mouse wheel. |
| `KeyBinding Forward { get; set; }` |  |
| `KeyBinding Back { get; set; }` |  |
| `KeyBinding Left { get; set; }` |  |
| `KeyBinding Right { get; set; }` |  |
| `KeyBinding Up { get; set; }` |  |
| `KeyBinding Down { get; set; }` |  |
| `KeyBinding Fast { get; set; }` |  |
| `KeyBinding Slow { get; set; }` |  |
| `KeyBinding Orbit { get; set; }` | Hold it to look around with the mouse. |
| `KeyBinding Pan { get; set; }` | Hold it to move with the mouse. |

## FirstPersonController {#firstpersoncontroller}

```csharp
public struct FirstPersonController
```

Lets the player look around with the mouse and walk with the [`FirstPersonController.Keys`](/nebula/api/components-camera/#firstpersoncontroller). Only does so while the cursor is captured, see [`Window.CaptureCursor`](/nebula/api/windowing/#window).

| Member | Description |
| -- | -- |
| `FirstPersonController()` | Lets the player look around with the mouse and walk with the [`FirstPersonController.Keys`](/nebula/api/components-camera/#firstpersoncontroller). Only does so while the cursor is captured, see [`Window.CaptureCursor`](/nebula/api/windowing/#window). |
| `const float EyeHeight` | How far the eyes are above the feet, for [`Camera3D.Offset`](/nebula/api/components-camera/#camera3d). |
| `float Sensitivity` | How far to turn for each count of the mouse, in radians. |
| `float WalkSpeed` |  |
| `float RunSpeed` |  |
| `FirstPersonKeys Keys` |  |
| `void Init(Entity self)` |  |
| `void Update(Entity self, Time uniform, ref CharacterController character, ref Camera3D camera)` |  |

## FirstPersonKeys {#firstpersonkeys}

```csharp
public record struct FirstPersonKeys
```

The controls of a [`FirstPersonController`](/nebula/api/components-camera/#firstpersoncontroller).

| Member | Description |
| -- | -- |
| `FirstPersonKeys()` | The controls of a [`FirstPersonController`](/nebula/api/components-camera/#firstpersoncontroller). |
| `KeyBinding Forward { get; set; }` |  |
| `KeyBinding Back { get; set; }` |  |
| `KeyBinding Left { get; set; }` |  |
| `KeyBinding Right { get; set; }` |  |
| `KeyBinding Run { get; set; }` |  |
| `KeyBinding Jump { get; set; }` |  |
