+++
title = 'Nebula.Animation'
url = '/nebula/api/animation/'
summary = '''[`AnimationChannel`](/nebula/api/animation/#animationchannel), [`AnimationClip`](/nebula/api/animation/#animationclip), [`AnimationInterpolation`](/nebula/api/animation/#animationinterpolation), [`AnimationPlayer`](/nebula/api/animation/#animationplayer), [`AnimationQuaternion`](/nebula/api/animation/#animationquaternion), [`AnimationVector`](/nebula/api/animation/#animationvector), [`IAnimationKey`](/nebula/api/animation/#ianimationkey), [`SkinnedModel`](/nebula/api/animation/#skinnedmodel)'''
+++

## AnimationChannel {#animationchannel}

```csharp
public sealed class AnimationChannel
```

Represents an animation channel within an animation with key points for positions, rotations and scales

| Member | Description |
| -- | -- |
| `required AnimationVector[] PositionKeys { get; init; }` |  |
| `required AnimationQuaternion[] RotationKeys { get; init; }` |  |
| `required AnimationVector[] ScaleKeys { get; init; }` |  |

## AnimationClip {#animationclip}

```csharp
public sealed class AnimationClip : IAsset
```

A single animation of a model, such as walking. Play it with an [`AnimationPlayer`](/nebula/api/animation/#animationplayer).

| Member | Description |
| -- | -- |
| `AnimationClip(string label, double duration, double ticksPerSecond, IReadOnlyDictionary<string, AnimationChannel> channels)` | A single animation of a model, such as walking. Play it with an [`AnimationPlayer`](/nebula/api/animation/#animationplayer). |
| `string Label { get; }` | Gets the readable label for this asset. |
| `double Duration { get; }` |  |
| `double TicksPerSecond { get; }` |  |
| `IReadOnlyDictionary<string, AnimationChannel> Channels { get; }` |  |

## AnimationInterpolation {#animationinterpolation}

```csharp
public enum AnimationInterpolation
```

How to get from one key of an animation to the next.

| Value | Description |
| -- | -- |
| `Step` | Keeps the value until the next key and then jumps to it. |
| `Linear` | Moves to the next key at a constant speed. |
| `SphericalLinear` | For rotations that turn at a constant speed. We use [`AnimationInterpolation.Linear`](/nebula/api/animation/#animationinterpolation) instead, which is faster and looks the same when the keys are close together. |
| `CubicSpline` | Follows a curve. We use [`AnimationInterpolation.Linear`](/nebula/api/animation/#animationinterpolation) instead, as the importer drops the tangents of the keys. Bake the curve to more keys when you export the model, if you see a difference. |

## AnimationPlayer {#animationplayer}

```csharp
public struct AnimationPlayer : IDebugComponent
```

Plays animations on an entity with a skeleton. Use [`AnimationPlayer.Play`](/nebula/api/animation/#animationplayer) to switch between them smoothly.

| Member | Description |
| -- | -- |
| `AnimationPlayer(Handle<AnimationClip> clip)` |  |
| `Handle<AnimationClip> CurrentClip { get; set; }` | The clip that is playing, or fading in. Setting this switches to it at once. |
| `double CurrentTime { get; set; }` | In seconds. This continues to increase when the clip starts again. |
| `float PlaybackSpeed { get; set; }` | Also applies to the clips that fade out and to the fade itself, so nothing moves when it's 0. |
| `bool IsPlaying { get; set; }` |  |
| `bool Loop { get; set; }` |  |
| `void Play(Handle<AnimationClip> clip, float fadeDuration = 0.2f, bool loop = true)` | Switches to another clip, by blending from the pose at this moment. Does nothing if it's already playing, so this can be called every frame. The previous clip continues until the new one is loaded. `fadeDuration`: In seconds, 0 switches at once. |
| `void RenderDebug(Entity entity)` |  |

## AnimationQuaternion {#animationquaternion}

```csharp
public readonly record struct AnimationQuaternion : IAnimationKey
```

The rotation of a bone at one time, relative to its parent. `Interpolation` is for the time until the next key.

| Member | Description |
| -- | -- |
| `AnimationQuaternion(double Time, Quaternion Value, AnimationInterpolation Interpolation)` | The rotation of a bone at one time, relative to its parent. `Interpolation` is for the time until the next key. |
| `double Time { get; init; }` |  |
| `Quaternion Value { get; init; }` |  |
| `AnimationInterpolation Interpolation { get; init; }` |  |

## AnimationVector {#animationvector}

```csharp
public readonly record struct AnimationVector : IAnimationKey
```

The position or the scale of a bone at one time. `Interpolation` is for the time until the next key.

| Member | Description |
| -- | -- |
| `AnimationVector(double Time, Vector3 Value, AnimationInterpolation Interpolation)` | The position or the scale of a bone at one time. `Interpolation` is for the time until the next key. |
| `double Time { get; init; }` |  |
| `Vector3 Value { get; init; }` |  |
| `AnimationInterpolation Interpolation { get; init; }` |  |

## IAnimationKey {#ianimationkey}

```csharp
public interface IAnimationKey
```

Lets one search find the keys around a time, for both vectors and rotations. [`IAnimationKey.Time`](/nebula/api/animation/#ianimationkey) is in ticks, see [`AnimationClip.TicksPerSecond`](/nebula/api/animation/#animationclip).

| Member | Description |
| -- | -- |
| `double Time { get; }` |  |
| `AnimationInterpolation Interpolation { get; }` |  |

## SkinnedModel {#skinnedmodel}

```csharp
public sealed class SkinnedModel : IAsset
```

A mesh with the skeleton that moves it. Can be shared by any number of entities.

| Member | Description |
| -- | -- |
| `string Label { get; }` | Gets the readable label for this asset. |
| `Handle<Mesh> Mesh { get; }` |  |
| `void Destroy()` | Called when this specific instance of the asset is destroyed. |
