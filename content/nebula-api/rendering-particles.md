+++
title = 'Nebula.Rendering.Particles'
url = '/nebula/api/rendering-particles/'
summary = '''[`ParticleEmitter`](/nebula/api/rendering-particles/#particleemitter), [`ParticleSystem`](/nebula/api/rendering-particles/#particlesystem)'''
+++

## ParticleEmitter {#particleemitter}

```csharp
public record struct ParticleEmitter : IDebugComponent
```

Emits particles from where the entity is, such as for fire, smoke or water. They only exist on the GPU, so there can be a lot of them. Everything can be changed at any time, which also applies to the particles that are already there unless it's about how they start.

Particles stay where they are when the entity moves, and are still there for the rest of their time when it's deleted. Use [`ParticleSystem.Clear`](/nebula/api/rendering-particles/#particlesystem) to remove them at once.

| Member | Description |
| -- | -- |
| `ParticleEmitter()` | Emits particles from where the entity is, such as for fire, smoke or water. They only exist on the GPU, so there can be a lot of them. Everything can be changed at any time, which also applies to the particles that are already there unless it's about how they start. Particles stay where they are when the entity moves, and are still there for the rest of their time when it's deleted. Use [`ParticleSystem.Clear`](/nebula/api/rendering-particles/#particlesystem) to remove them at once. |
| `float Rate` | How many particles there are per second. Can be 0 if there are only bursts. |
| `float MinAge` | How long a particle exists in seconds, at least and at most. |
| `float MaxAge` | How long a particle exists in seconds, at least and at most. |
| `EmitterShape Shape` | Where particles start. |
| `Vector3 ShapeSize` | How wide, high and deep the shape is. Not used for a point, and a ring has no height. |
| `Vector3 MinVelocity` | How fast a particle starts, a random value between this and [`ParticleEmitter.MaxVelocity`](/nebula/api/rendering-particles/#particleemitter). It rotates together with the entity. |
| `Vector3 MaxVelocity` | How fast a particle starts, a random value between this and [`ParticleEmitter.MaxVelocity`](/nebula/api/rendering-particles/#particleemitter). It rotates together with the entity. |
| `float Spread` | How fast a particle starts at most to move away from the center of the shape. In any direction for a point. |
| `float MinSize` | How large a particle starts, at least and at most. |
| `float MaxSize` | How large a particle starts, at least and at most. |
| `float EndScale` | How large a particle is at its end, compared to its start. |
| `Vector4 StartColor` | The color and opacity of new particles. The color can be more than 1 for particles that glow, light has no effect on any of them. |
| `Vector4 EndColor` | The color and opacity of a particle at its end. |
| `float FadeIn` | Which part of its time a particle needs to appear, from 0 to 1. |
| `bool IsAdditive` | If particles are added to what is behind them, such as for fire. Otherwise they are in front of it. |
| `float GravityScale` | How strong gravity is, compared to the real one. Particles rise if it's negative. |
| `float Drag` | How much air slows particles down. |
| `float Turbulence` | How much particles are pushed around by the air. |
| `float Spin` | How fast particles rotate at most, in degrees per second. They start at any angle unless it's 0. |
| `float Stretch` | Makes particles as long as the way they move in this many seconds. They don't rotate then. |
| `float Softness` | At which distance to a surface particles start to fade out. Without it there is a hard line where they meet. |
| `bool Collides` | If particles stay in front of surfaces. This only works for surfaces the camera can see. |
| `float Bounce` | How much of its speed a particle has after it has hit a surface, from 0 to 1. |
| `float MaxAgeAfterHit` | How long a particle still exists after it has hit a surface, at most and in seconds. Such as for drops that splash. |
| `Handle<GpuTexture>? Texture` | What a particle looks like, multiplied by its color. It's a soft circle without one. |
| `void Burst(uint count)` | Emits a number of particles at once, in the next frame. |
| `void Init(Entity self)` |  |
| `void Destroy()` |  |
| `void RenderDebug(Entity entity)` |  |

## ParticleSystem {#particlesystem}

```csharp
public sealed class ParticleSystem
```

Moves and draws the particles of every [`ParticleEmitter`](/nebula/api/rendering-particles/#particleemitter). The CPU only tells the GPU about the emitters and how many particles they have in a frame.

| Member | Description |
| -- | -- |
| `const uint MaxParticles` | How many particles there can be at once, of all emitters together. No new ones are emitted once there are this many. Changing it also needs a change in particle\_common.slang. |
| `const uint MaxEmitters` | How many emitters there can be at once. Deleted ones count for as long as they have particles. |
| `void Clear()` | Removes all particles, but not the emitters. Use it when nothing of the scene stays the same. |
| `void Dispose()` |  |
