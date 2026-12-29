+++
title = 'Nebula.Audio.Components'
url = '/nebula/api/audio-components/'
summary = '''[`AudioListener`](/nebula/api/audio-components/#audiolistener), [`AudioPlayer`](/nebula/api/audio-components/#audioplayer)'''
+++

## AudioListener {#audiolistener}

```csharp
public record struct AudioListener
```

Where sounds are heard from, usually the camera. There can only be one at a time.

| Member | Description |
| -- | -- |
| `void Init(Entity self)` |  |
| `void Update(Entity self, ref GlobalTransform transform)` |  |

## AudioPlayer {#audioplayer}

```csharp
public record struct AudioPlayer
```

Plays a sound at the position of the entity, as heard by the [`AudioListener`](/nebula/api/audio-components/#audiolistener). Everything but the sound can be changed at any time.

| Member | Description |
| -- | -- |
| `AudioPlayer(Handle<AudioSource> Source)` | Plays a sound at the position of the entity, as heard by the [`AudioListener`](/nebula/api/audio-components/#audiolistener). Everything but the sound can be changed at any time. |
| `Handle<AudioSource> Source { get; set; }` |  |
| `bool IsPlaying { get; set; }` | Goes back to false at the end of the sound, unless it's looping. Setting it again after that plays it from the start, and otherwise from where it was stopped. |
| `bool IsLooping { get; set; }` |  |
| `bool IsSpatial { get; set; }` | If the sound comes from the entity. Otherwise it's the same everywhere, such as for music. |
| `float Volume { get; set; }` | 1 is unchanged. |
| `float Pitch { get; set; }` | How fast it's played, which also makes it higher. |
| `float MinDistance { get; set; }` | Up to where it's at full volume. It's half as loud at twice the distance. |
| `void Init(Entity self)` |  |
| `void Destroy()` |  |
| `void Update(ref GlobalTransform transform)` |  |
