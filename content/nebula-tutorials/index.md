+++
title = 'Nebula Tutorials'
date = 2026-12-29T00:00:00-00:00
draft = false
url = '/nebula/tutorials/'
+++

These are small tutorials that each show how to use a few components. Together they make a little game, where you walk around, collect coins and sit at a campfire with a friend. Each one adds to the one before, but if you only came for the particles, feel free to skip ahead.

![The finished game at night, with a campfire, coins, a lantern and someone who follows you](coin_game.jpg)

How everything works, and why it works that way, is in the [docs](/nebula/), and all types are in the [API reference](/nebula/api/). These only explain what is needed to get going.

## A First Scene

Games live in the Nebula repository for now, as there is no package yet. Create a folder next to `Nebula.Playground`, such as `CoinGame`, with a `CoinGame.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>$(NebulaTargetFramework)</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    <Platforms>x64;ARM64</Platforms>
    <PublishAot>true</PublishAot>
    <InvariantGlobalization>true</InvariantGlobalization>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\Nebula\Nebula.csproj" />
    <Content Include="Assets\**" CopyToOutputDirectory="IfDifferent" />
  </ItemGroup>

</Project>
```

`Program.cs` starts the engine with our game:

```csharp
using CoinGame;
using Nebula;
using Nebula.Graphics.Abstractions;

var engine = new NebulaEngine(new Game(), new EngineConfig
{
    AppName = "Coin Game",
    WindowWidth = 1600,
    WindowHeight = 900,

    // The HDR effect already corrects the gamma
    SurfaceFormat = GpuTextureFormat.RGBA8Unorm,

    Headless = HeadlessConfig.FromArguments(args),
});

engine.Run();
```

The game itself is a class that implements `IApp`. The engine calls its methods, and all of them are optional. This is `Game.cs`, with all of the usings that we need later on as well:

```csharp
using Frent;
using Nebula;
using Nebula.Animation;
using Nebula.Assets;
using Nebula.Audio;
using Nebula.Audio.Components;
using Nebula.Components;
using Nebula.Components.Camera;
using Nebula.Events;
using Nebula.Extensions;
using Nebula.Graphics.Abstractions;
using Nebula.Meshing;
using Nebula.Networking;
using Nebula.Physics;
using Nebula.Physics.Components;
using Nebula.PostProcessing.Effects;
using Nebula.Rendering;
using Nebula.Rendering.Buffers;
using Nebula.Rendering.Components;
using Nebula.Rendering.Materials;
using Nebula.Rendering.Particles;
using Nebula.UI;
using Nebula.Windowing;
using System.Numerics;

namespace CoinGame;

public sealed class Game : IApp
{
    private SceneRenderer _renderer = default!;

    private Handle<Mesh> _cube;
    private Handle<PbrMaterial> _grass;

    private Entity _camera;
    private Entity _sun;

    public void Initialize(NebulaEngine engine)
    {
        _renderer = new SceneRenderer(engine) { Sky = new Sky(), AmbientIntensity = 0.3f };

        var effects = _renderer.PostProcessing;
        effects.AddAmbientOcclusion(engine);
        effects.Add(new BloomEffect(engine));
        effects.Add(new HDREffect(engine));

        _cube = engine.Assets.Add(MeshData.Cuboid(Vector3.One));

        _grass = AddMaterial(engine, "grass", new Vector3(0.05f, 0.14f, 0.03f));

        var world = engine.World;

        AddBox(world, "ground", _grass, new Vector3(0f, -0.5f, 0f), new Vector3(60f, 1f, 60f), BodyType.Static);

        _sun = world.CreateLight("sun", LightComponent.Directional(new Vector3(1f, 0.95f, 0.85f), intensity: 2.5f), new Vector3(-0.5f, -1f, -0.3f));

        _camera = world.Create(
            new EntityName("camera"),
            Transform3D.Identity.WithTranslation(new Vector3(0f, 2f, 8f)),
            new Camera3D(yaw: -MathF.PI / 2f, pitch: 0f),
            new CameraController(Vector3.Zero, initialDistance: 8f));
    }

    private static Handle<PbrMaterial> AddMaterial(NebulaEngine engine, string name, Vector3 color) =>
        engine.Assets.Add(new PbrMaterial(engine, name) { DiffuseColor = new Vector4(color, 1f), Roughness = 0.9f });

    private Entity AddBox(World world, string name, Handle<PbrMaterial> material, Vector3 center, Vector3 size, BodyType type, float? mass = null) =>
        world.CreateBody(
            name,
            _cube,
            material,
            Transform3D.Identity.WithTranslation(center).WithScale(size),
            new PhysicsBody(PhysicsShape.CreateBox(size), type) { Mass = mass, Friction = 0.7f });

    public void OnWindowResize(NebulaEngine engine, int width, int height) => _renderer.Resize(width, height);

    public void LateUpdate(NebulaEngine engine, float deltaTime) => _renderer.LateUpdate(engine.World, deltaTime);

    public void Render(NebulaEngine engine, GpuTexture surfaceTexture, GpuTexture? multiSampleTexture) =>
        _renderer.Render(surfaceTexture, multiSampleTexture);

    public void Destroy(NebulaEngine engine) => _renderer.Dispose();
}
```

Start it from the folder of the game:

```powershell
dotnet run
```

You should see a green field below a blue sky. Hold the right mouse button to look around, and use the mouse wheel to zoom.

- `Initialize` is called once, before anything is shown. Create your materials, effects and shaders in here and not when they are needed for the first time, as a [published game](#publishing) only contains the shaders of what exists by then
- The scene is made of **entities**, and what an entity is depends on its **components**. The camera has a `Camera3D`, and moves because of the `CameraController`. The camera also needs a `Projection`, but as `Camera3D` [requires](/nebula/#required-components) one, a default one is added
- Meshes and materials are **assets**. We only keep a `Handle` to them, so any number of entities can share the same cube. `MeshData` has a method for each simple shape, and adding one to the assets turns it into a mesh
- The cube has a size of one, so the scale of the transform is its real size. The physics doesn't know about the scale, which is why the shape has a size of its own
- The sun shines along its position instead of being there. Only the direction matters, how far away it is makes no difference
- The scene is rendered in HDR and never shown directly, so there has to be at least one effect. The `HDREffect` turns it into what a display can show, and belongs at the end

## Walking Around

We don't need to write any code for walking, there is a component for it. Replace the camera with a player:

```csharp
_camera = world.Create(
    new EntityName("player"),
    Transform3D.Identity.WithTranslation(new Vector3(0f, 0f, 8f)),
    new Camera3D(yaw: -MathF.PI / 2f, pitch: 0f) { Offset = new Vector3(0f, FirstPersonController.EyeHeight, 0f) },
    new FirstPersonController(),
    new AudioListener());
```

| Component | What It Does |
| -- | -- |
| `FirstPersonController` | Looks around with the mouse, and tells the character where to walk |
| `CharacterController` | Walks, falls, climbs stairs and slides along walls. The `FirstPersonController` requires it, so we don't have to add it |
| `Camera3D` | What we see. The transform of a character is at its feet, so the `Offset` moves the camera to the eyes |
| `AudioListener` | Where sounds are heard from. There can only be one of them |

The `FirstPersonController` only does something while the mouse is captured, as the menu needs it at other times. Capture it with a click and release it with escape:

```csharp
public void Update(NebulaEngine engine, float deltaTime)
{
    if (Input.WasPressed(Key.Escape)) engine.Window.ReleaseCursor();
    if (!Input.WasPressed(Key.LeftButton)) return;

    if (engine.Window.IsCursorOverClient) engine.Window.CaptureCursor();
}
```

Walk with WASD, run with shift and jump with space. The speeds and keys are fields of the `FirstPersonController`.

For anything else that walks, such as an animal or an enemy, add only a `CharacterController` and set its `TargetVelocity`. We do that [later on](#someone-to-follow-you).

## Your Own Component

A component is a struct with some data. It can also have an `Update` method, which then runs every frame for every entity that has it. This one turns things around:

```csharp
using Frent;
using Frent.Components;
using Nebula;
using Nebula.Animation;
using Nebula.Assets;
using Nebula.Components;
using Nebula.Physics.Components;
using Nebula.Rendering.Components;
using System.Numerics;

namespace CoinGame;

/// <summary>
///     Turns an entity around, in radians per second.
/// </summary>
public record struct Spin(float Speed) : IUniformUpdate<Time, Transform3D>
{
    [Update]
    public readonly void Update(Time time, ref Transform3D transform) =>
        transform.Rotation *= Quaternion.CreateFromAxisAngle(Vector3.UnitY, Speed * time.DeltaTime);
}
```

The interface decides what `Update` gets:

| Interface | `Update` Gets |
| -- | -- |
| `IUpdate<A>` | Another component of the same entity |
| `IEntityUpdate<A>` | The same, and the entity itself |
| `IUniformUpdate<U, A>` | Something that exists once for the whole world, such as `Time`, and the component |
| `IEntityUniformUpdate<U, A>` | All of the above |

Each of these can have more than one component. The attribute decides when it runs: `[EarlyUpdate]` is before the physics, `[Update]` is after `Update` of the app, and `[LateUpdate]` is once everything has moved.

A component can also be empty, to mark what an entity is. We use this one for the coins:

```csharp
/// <summary>
///     Can be picked up by the player.
/// </summary>
public struct Coin;
```

## Collecting Coins

A coin is a trigger, which is a body that others go through. The physics tells us when something enters it.

First we need a mesh, a material and a sound. Put any short sound into `Assets/Audio/coin.wav`, and add this to the game:

```csharp
private const int CoinCount = 8;

private Handle<Mesh> _cylinder;
private Handle<PbrMaterial> _gold;
private Handle<AudioSource> _coinSound;
private int _coins;
```

```csharp
// In Initialize
_cylinder = engine.Assets.Add(MeshData.Cylinder(radius: 0.5f, height: 1f));

_gold = engine.Assets.Add(new PbrMaterial(engine, "gold")
{
    DiffuseColor = new Vector4(1f, 0.7f, 0.1f, 1f),
    Roughness = 0.3f,
});

_coinSound = engine.Assets.Load<AudioSource>("Assets/Audio/coin.wav");

for (var i = 0; i < CoinCount; i++)
{
    var (sin, cos) = MathF.SinCos(i * MathF.Tau / CoinCount);
    AddCoin(world, new Vector3(cos * 6f, 1f, sin * 6f));
}
```

```csharp
private void AddCoin(World world, Vector3 position)
{
    var coin = world.CreatePivot("coin", Transform3D.Identity.WithTranslation(position));
    coin.Add(new Coin());
    coin.Add(new PhysicsBody(PhysicsShape.CreateSphere(0.4f), BodyType.Static) { IsTrigger = true });

    // A cylinder stands upright, so it's turned to stand on its edge
    var model = Transform3D.Identity
        .WithScale(new Vector3(0.5f, 0.06f, 0.5f))
        .WithRotation(Quaternion.CreateFromAxisAngle(Vector3.UnitX, MathF.PI / 2f));

    var spinner = world.CreatePivot("coin_spinner", Transform3D.Identity, parent: coin);
    spinner.Add(new Spin(Speed: 2f));
    world.CreateRenderable("coin_model", _cylinder, _gold, model, parent: spinner);
}
```

The coin is made of three entities. The first one is the trigger, the second one is a child of it that spins, and the third one is what we see. If the trigger itself would spin, then the physics would have to move its body every frame for no reason. Deleting the coin also deletes its children.

Now read the events in `Update`, before it checks the mouse:

```csharp
var world = engine.World;

foreach (var entered in world.Read<TriggerEntered, Coin>())
{
    if (!entered.Self.IsAlive || entered.Other != _camera) continue;

    engine.Audio.PlayAt(_coinSound, entered.Self.Get<Transform3D>().Translation);
    entered.Self.Delete();
    _coins++;
}
```

`Read<TriggerEntered, Coin>` only gives us the events of entities with a `Coin`, and `Self` is always the coin. The `Other` can be anything that moves, so we check that it's the player. Otherwise a crate could collect coins as well.

## A Counter & A Menu

The UI is drawn from scratch every frame, so there is nothing to keep in sync. If something should not be there, we just don't draw it. Add a `UIContext`:

```csharp
private UIContext _ui = default!;
private float _volume = 1f;
```

```csharp
// At the end of Initialize
_ui = new UIContext(engine);
```

And use it after the scene is rendered:

```csharp
public void Render(NebulaEngine engine, GpuTexture surfaceTexture, GpuTexture? multiSampleTexture)
{
    _renderer.Render(surfaceTexture, multiSampleTexture);

    _ui.BeginFrame();
    DrawUI(engine);
    _ui.EndFrame(surfaceTexture);
}

private void DrawUI(NebulaEngine engine)
{
    using (_ui.FrostPanel("Coins"u8, new() { Padding = 14, Floating = Floating.At(Anchor.TopLeft) with { Offset = new Vector2(16f, 16f) } }))
    {
        if (_coins < CoinCount) _ui.Text($"Coins: {_coins} / {CoinCount}");
        else _ui.Text("You found all of them!"u8);
    }

    if (!engine.Window.IsCursorCaptured) DrawMenu(engine);
}

private void DrawMenu(NebulaEngine engine)
{
    using (_ui.FrostPanel("Menu"u8, new()
    {
        Width = 360,
        Padding = 24,
        Gap = 14,
        Direction = Direction.Down,
        Floating = Floating.At(Anchor.Center),
    }))
    {
        _ui.Heading("Coin Game"u8);

        _ui.Text("Volume"u8);
        if (_ui.Slider("Volume"u8, ref _volume, 0f, 1f)) engine.Audio.Volume = _volume;

        if (_ui.Button("Play"u8, new() { Kind = ButtonKind.Primary, Width = Size.Grow })) engine.Window.CaptureCursor();
        if (_ui.Button("Quit"u8, new() { Width = Size.Grow })) engine.Exit();
    }
}

public void Destroy(NebulaEngine engine)
{
    _ui.Dispose();
    _renderer.Dispose();
}
```

The menu is there whenever the mouse is not captured, so escape already opens it. Only a click next to it should start the game, so `Update` has to check that the UI doesn't use the mouse:

```csharp
if (engine.Window.IsCursorOverClient && !_ui.UsesMouse) engine.Window.CaptureCursor();
```

Everything inside of a `using` is inside of that panel. Text in `"..."u8` is stored in the way the UI needs it, and the text with the numbers is written into a buffer that is reused, so neither allocates.

## Something To Throw

Dynamic bodies are moved by the physics. We need some crates to throw something at:

```csharp
private Handle<Mesh> _sphere;
private Handle<PbrMaterial> _wood;
```

```csharp
// In Initialize
_sphere = engine.Assets.Add(MeshData.Sphere(Vector3.One));
_wood = AddMaterial(engine, "wood", new Vector3(0.2f, 0.1f, 0.05f));

for (var i = 0; i < 6; i++)
{
    AddBox(world, "crate", _wood, new Vector3(-10f, 0.5f + i / 2, i % 2 * 1.1f), Vector3.One, BodyType.Dynamic, mass: 20f);
}
```

A click throws a ball if the mouse is already captured. The end of `Update` is now:

```csharp
if (engine.Window.IsCursorCaptured) ThrowBall(world);
else if (engine.Window.IsCursorOverClient && !_ui.UsesMouse) engine.Window.CaptureCursor();
```

```csharp
private void ThrowBall(World world)
{
    const float Size = 0.3f;

    var camera = _camera.Get<Camera3D>();
    var direction = camera.GetForwardDirection();
    var position = camera.GetPosition(_camera.Get<Transform3D>()) + direction * 0.8f;

    var ball = world.CreateBody(
        "ball",
        _sphere,
        _gold,
        Transform3D.Identity.WithTranslation(position).WithScale(Size),
        new PhysicsBody(PhysicsShape.CreateSphere(Size / 2f), BodyType.Dynamic) { Mass = 5f, IsFast = true });

    ball.Get<PhysicsBody>().Velocity = direction * 20f;
}
```

- Without a `Mass` it depends on the size, as if everything was made out of water. A crate would then weigh a ton, and the ball would just bounce off
- `IsFast` is for small things that move quickly. They could otherwise be in front of a wall in one step and behind it in the next
- The `Velocity` can only be set once the body is part of an entity, as it doesn't exist in the physics before that

If you want to know what the player looks at instead, such as for opening a door, use a [ray cast](/nebula/#ray-casts).

## A Lantern In Your Hand

A child of the camera turns left and right together with it, but does not look up and down. This is what you want for something like a shadow or a body, but not for what the player holds. `AttachedToCamera` keeps an entity at the same place on the screen:

```csharp
private Handle<PbrMaterial> _glow;
```

```csharp
// In Initialize, once there is a camera
_glow = engine.Assets.Add(new PbrMaterial(engine, "glow")
{
    EmissiveColor = new Vector3(1f, 0.6f, 0.2f),
    EmissiveStrength = 3f,
});

AddLantern(world);
```

```csharp
private void AddLantern(World world)
{
    var lantern = world.CreatePivot("lantern", Transform3D.Identity);
    lantern.Add(new AttachedToCamera(_camera, new Vector3(0.5f, -0.35f, -1.1f), Quaternion.Identity));

    world.CreateRenderable("lantern_glass", _cube, _glow, Transform3D.Identity.WithScale(new Vector3(0.08f, 0.12f, 0.08f)), parent: lantern, castsShadows: false);
    world.CreateRenderable("lantern_top", _cube, _wood, Transform3D.Identity.WithTranslation(new Vector3(0f, 0.075f, 0f)).WithScale(new Vector3(0.1f, 0.03f, 0.1f)), parent: lantern, castsShadows: false);
    world.CreateLight("lantern_light", LightComponent.Point(new Vector3(1f, 0.7f, 0.4f), intensity: 1.5f, range: 8f), Vector3.Zero, parent: lantern);
}
```

The position is to the right, up and back, so a negative Z is in front of the camera. To move it, such as for aiming or swinging it while walking, change the `Position` of the component.

A glowing material looks bright but does not light anything around it, which is why the lantern also has a light. Keep the `range` of lights as short as you can, as lights that don't reach a pixel cost almost nothing.

## A Campfire

A fire is made of particles, a light and a sound. Put a sound that can be repeated into `Assets/Audio/fire.wav`, and call `AddCampfire(engine, new Vector3(4f, 0f, -2f));` in `Initialize`:

```csharp
private void AddCampfire(NebulaEngine engine, Vector3 position)
{
    var world = engine.World;

    for (var i = 0; i < 3; i++)
    {
        var log = Transform3D.Identity
            .WithTranslation(position + new Vector3(0f, 0.1f, 0f))
            .WithRotation(Quaternion.CreateFromAxisAngle(Vector3.UnitY, i * MathF.PI / 3f))
            .WithScale(new Vector3(1.2f, 0.2f, 0.2f));
        world.CreateRenderable("log", _cube, _wood, log);
    }

    world.CreateParticles("flames", new ParticleEmitter
    {
        Rate = 110f,
        MinAge = 0.45f,
        MaxAge = 1.1f,
        Shape = EmitterShape.Sphere,
        ShapeSize = new Vector3(0.8f, 0.2f, 0.8f),
        MinVelocity = new Vector3(-0.1f, 0.7f, -0.1f),
        MaxVelocity = new Vector3(0.1f, 1.7f, 0.1f),
        Turbulence = 2f,
        MinSize = 0.35f,
        MaxSize = 0.65f,
        EndScale = 0.25f,
        FadeIn = 0.15f,
        StartColor = new Vector4(1f, 0.36f, 0.07f, 0.5f),
        EndColor = new Vector4(0.8f, 0.1f, 0.01f, 0f),
        IsAdditive = true,
    }, position + new Vector3(0f, 0.3f, 0f));

    var light = world.CreateLight("fire_light", LightComponent.Point(new Vector3(1f, 0.5f, 0.2f), intensity: 6f, range: 12f), position + new Vector3(0f, 0.8f, 0f));
    light.Add(new Flicker(Intensity: 6f));

    world.CreateSound("fire_sound", new AudioPlayer(engine.Assets.Load<AudioSource>("Assets/Audio/fire.wav")) { IsLooping = true }, position);
}
```

There are 110 new particles every second. Each one starts somewhere on the ground, moves up while it gets smaller and darker, and is gone after about a second. `IsAdditive` adds them to what is behind, so the middle of the fire is the brightest. Use this for anything that glows, but not for smoke or dust.

A light that never changes would look odd next to it. This component makes it flicker, by adding two waves that don't line up:

```csharp
/// <summary>
///     Makes a light flicker like a fire.
/// </summary>
public record struct Flicker(float Intensity) : IUniformUpdate<Time, LightComponent>
{
    private float _time;

    [Update]
    public void Update(Time time, ref LightComponent light)
    {
        _time += time.DeltaTime;
        light.Intensity = Intensity * (1f + 0.15f * MathF.Sin(_time * 11f) + 0.1f * MathF.Sin(_time * 23f));
    }
}
```

The `AudioPlayer` is for sounds that belong to an entity. It gets quieter as you walk away, and stops when the entity is deleted. Short sounds such as the one of the coins don't need an entity, for those there is `PlayAt`.

## Someone To Follow You

This needs a model with a skeleton, and two animations for it. Models can be `.fbx`, `.gltf`, `.glb` or `.dae` files, and one file can have several animations. The part after the `#` is the name of the one we want:

```csharp
private void AddFollower(NebulaEngine engine)
{
    var assets = engine.Assets;

    var idle = assets.Load<AnimationClip>("Assets/Models/idle.fbx#Root|Idle");
    var run = assets.Load<AnimationClip>("Assets/Models/run.fbx#Root|Run");
    var material = assets.Add(new PbrMaterial(engine, "robot") { DiffuseTexture = assets.Load<GpuTexture>("Assets/Textures/robot.png") });

    var follower = engine.World.CreateSkinnedModel(
        "follower",
        assets.Load<SkinnedModel>("Assets/Models/robot.fbx"),
        material,
        Transform3D.Identity.WithTranslation(new Vector3(-4f, 0f, -6f)).WithScale(0.005f),
        new AnimationPlayer(idle) { IsPlaying = true });

    follower.Add(new CharacterController());
    follower.Add(new Follower(_camera, idle, run));
}
```

Call `AddFollower(engine);` in `Initialize`. The `Follower` component walks to its target, and stops once it's close enough:

```csharp
/// <summary>
///     Walks to another entity, and waits next to it.
/// </summary>
public record struct Follower(Entity Target, Handle<AnimationClip> Idle, Handle<AnimationClip> Run) : IUniformUpdate<Time, Transform3D, CharacterController, AnimationPlayer>
{
    private const float Speed = 4f;
    private const float Distance = 2.5f;

    [Update]
    public readonly void Update(Time time, ref Transform3D transform, ref CharacterController character, ref AnimationPlayer animation)
    {
        if (!Target.IsAlive) return;

        var way = Target.Get<Transform3D>().Translation - transform.Translation;
        way.Y = 0f;

        var isWalking = way.Length() > Distance;
        character.TargetVelocity = isWalking ? Vector3.Normalize(way) * Speed : Vector3.Zero;
        animation.Play(isWalking ? Run : Idle);

        // Models face -Z. It turns a part of the way each frame, so it doesn't turn around at once
        var rotation = Quaternion.CreateFromAxisAngle(Vector3.UnitY, MathF.Atan2(-way.X, -way.Z));
        transform.Rotation = Quaternion.Slerp(transform.Rotation, rotation, 1f - MathF.Exp(-10f * time.DeltaTime));
    }
}
```

- `Play` does nothing if that clip is already playing, so it can be called every frame. Otherwise it blends from one to the other
- It walks straight at you, and only slides along what is in the way. Finding a way around a building is not part of the engine
- The scale depends on the model. Many of them are in centimetres, and some are in units that nobody knows

## Day & Night

The sun is a directional light that shines along its position, so moving it around a circle gives us a day. The sky draws the sun wherever the light comes from, but its colors are up to us:

```csharp
private float _hour = 10f;
```

```csharp
private void UpdateSun(float deltaTime)
{
    // A day takes two minutes. It rises at 6 and goes down at 18
    _hour = (_hour + deltaTime * 24f / 120f) % 24f;

    var (height, side) = MathF.SinCos((_hour - 6f) / 24f * MathF.Tau);
    var day = Math.Clamp(height * 4f, 0f, 1f);

    _sun.Get<Transform3D>().Translation = -new Vector3(side, height, 0.4f);
    ref var light = ref _sun.Get<LightComponent>();
    light.Color = Vector3.Lerp(new Vector3(1f, 0.4f, 0.15f), new Vector3(1f, 0.95f, 0.85f), day);
    light.Intensity = 2.5f * day;

    var sky = _renderer.Sky!;
    sky.ZenithColor = Vector3.Lerp(new Vector3(0.002f, 0.004f, 0.012f), new Vector3(0.1f, 0.28f, 0.7f), day);
    sky.HorizonColor = Vector3.Lerp(new Vector3(0.01f, 0.015f, 0.03f), new Vector3(0.5f, 0.68f, 0.9f), day);
    sky.GroundColor = Vector3.Lerp(new Vector3(0.001f, 0.002f, 0.001f), new Vector3(0.05f, 0.1f, 0.04f), day);
    sky.StarBrightness = 1f - day;

    _renderer.AmbientIntensity = 0.02f + 0.28f * day;
}
```

Call `UpdateSun(deltaTime);` in `Update`, before it checks the mouse.

The `AmbientIntensity` is the light that comes from everywhere. The sky does not change it by itself, so without that line the night would be as bright as the day. This is also when the campfire and the lantern start to look good.

## Playing Together

One player hosts the game and the others join. Each player owns the entities that they share, and everyone else sees a copy of them. All we have to do is to say how such a copy looks, and to add `Networked` to what should be shared:

```csharp
private void AddNetwork(NebulaEngine engine)
{
    engine.Network.RegisterKind("player", CreateOtherPlayer, maxPerPlayer: 1);
    _camera.Add(new Networked("player"));
}

private Entity CreateOtherPlayer(World world, byte player)
{
    // The transform of a player is at the feet
    var other = world.CreatePivot($"player_{player}", Transform3D.Identity);
    world.CreateRenderable("body", _cylinder, _wood, Transform3D.Identity.WithTranslation(new Vector3(0f, 0.7f, 0f)).WithScale(new Vector3(0.6f, 1.4f, 0.6f)), parent: other);
    world.CreateRenderable("head", _sphere, _gold, Transform3D.Identity.WithTranslation(new Vector3(0f, 1.6f, 0f)).WithScale(0.4f), parent: other);

    return other;
}

private static void UpdateNetwork(NebulaEngine engine)
{
    var network = engine.Network;
    if (network.State != NetworkState.Offline) return;

    if (Input.WasPressed(Key.H)) network.Host();
    if (Input.WasPressed(Key.J)) network.Join("127.0.0.1");
}
```

Call `AddNetwork(engine);` at the end of `Initialize`, and `UpdateNetwork(engine);` in `Update`, before it checks the mouse. Start the game twice, press H in one of them and J in the other, and you will see each other. For playing on two computers, use the address of the host instead of `127.0.0.1`.

![Another player, next to someone who follows us](other_player.jpg)

- The entity that we share is the camera, which has no mesh. We would otherwise see ourselves from the inside. The others create theirs with `CreateOtherPlayer`, so it can look completely different
- The transform is always shared. Any other component needs a call to `SyncComponent` first, such as `SyncComponent<Health>()`
- The coins are not shared here, so everyone has their own. To share them, the host would add them with a `Networked` component, and the others would use `SendToHost` to say that they collected one

The [networking section](/nebula/#networking) explains the rest.

## Taking A Picture

As we passed `HeadlessConfig` to the engine, the game can also run without a window and save its last frame. This is how we test the engine, and it's useful to see if a change broke something:

```powershell
dotnet run -- --headless picture.png --frames 120
```

There is no mouse or keyboard in this mode, and every frame takes exactly 1/60 of a second. The same game will always give you the same picture.

## Publishing

This creates a folder with everything that is needed to play the game, without having to install .NET:

```powershell
dotnet publish -c Release -r win-x64
```

The game is started once while publishing, to [prepare its assets and shaders](/nebula/#published-games). That run creates everything in `Initialize`, so create materials with your own shaders there and not when they are needed for the first time.
