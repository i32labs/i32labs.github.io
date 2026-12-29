+++
title = 'Nebula.Audio'
url = '/nebula/api/audio/'
summary = '''[`AudioManager`](/nebula/api/audio/#audiomanager), [`AudioSource`](/nebula/api/audio/#audiosource)'''
+++

## AudioManager {#audiomanager}

```csharp
public sealed class AudioManager
```

Plays sounds. Use an [`AudioPlayer`](/nebula/api/audio-components/#audioplayer) for those that belong to an entity, and [`AudioManager.Play`](/nebula/api/audio/#audiomanager) or [`AudioManager.PlayAt`](/nebula/api/audio/#audiomanager) for short ones that only have to be started.

| Member | Description |
| -- | -- |
| `AudioManager(ILogger logger, bool useDevice = true)` | `useDevice`: False to never play anything out loud, such as for tests. |
| `const int MaxOneShots` | How many sounds can be played at once with [`AudioManager.Play`](/nebula/api/audio/#audiomanager) and [`AudioManager.PlayAt`](/nebula/api/audio/#audiomanager). |
| `bool HasDevice { get; }` | If anything can be heard. Without it sounds go on as usual, but only as fast as [`AudioManager.Update`](/nebula/api/audio/#audiomanager) is called. |
| `float Volume { get; set; }` | How loud everything is, 1 is unchanged. |
| `void Play(Handle<AudioSource> sound, float volume = 1f, float pitch = 1f)` | Plays a sound once that is equally loud everywhere, such as for the UI. It's skipped if it hasn't loaded yet, or if there are already too many. `pitch`: How fast it's played, which also makes it higher. |
| `void PlayAt(Handle<AudioSource> sound, Vector3 position, float volume = 1f, float pitch = 1f, float minDistance = 1f)` | Plays a sound once at a position in the world. It's skipped if it hasn't loaded yet, or if there are already too many. `pitch`: How fast it's played, which also makes it higher. `minDistance`: Up to where it's at full volume. It's half as loud at twice the distance. |
| `void StopOneShots()` | Stops everything that was started with [`AudioManager.Play`](/nebula/api/audio/#audiomanager) or [`AudioManager.PlayAt`](/nebula/api/audio/#audiomanager). |
| `void Dispose()` |  |

## AudioSource {#audiosource}

```csharp
public sealed class AudioSource : IAsset
```

A sound that is loaded, and can be played any number of times at once.

| Member | Description |
| -- | -- |
| `string Label { get; }` | Gets the readable label for this asset. |
| `string Source { get; }` | Gets the source of the audio on disk. |
| `void Destroy()` | Called when this specific instance of the asset is destroyed. |
