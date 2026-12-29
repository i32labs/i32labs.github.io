+++
title = 'Nebula.Windowing'
url = '/nebula/api/windowing/'
summary = '''[`Input`](/nebula/api/windowing/#input), [`Key`](/nebula/api/windowing/#key), [`KeyBinding`](/nebula/api/windowing/#keybinding), [`Window`](/nebula/api/windowing/#window), [`WindowMode`](/nebula/api/windowing/#windowmode)'''
+++

## Input {#input}

```csharp
public static class Input
```

The keys and mouse buttons. This stays the same for the whole frame.

Everything is up while it's meant for something else: another app, the UI or the debug windows.

| Member | Description |
| -- | -- |
| `static bool IsDown(KeyBinding key)` | Whether it's held down. |
| `static bool WasPressed(KeyBinding key)` | Whether it was pressed since the last frame. For anything that happens once, such as a jump. |
| `static bool WasReleased(KeyBinding key)` | Whether it was let go since the last frame. This includes when something else gets the input while it's held. |
| `static float GetAxis(KeyBinding negative, KeyBinding positive)` | Gets -1 or 1 for the one that is held down, and 0 for none or both. |

## Key {#key}

```csharp
public enum Key
```

A key of the keyboard or a button of the mouse. This is what a key means and not where it is, so it follows the layout of the keyboard.

The numbers have no meaning, except that they follow each other for digits, letters and function keys.

| Value | Description |
| -- | -- |
| `None` |  |
| `LeftButton` |  |
| `RightButton` |  |
| `MiddleButton` |  |
| `XButton1` |  |
| `XButton2` |  |
| `Shift` |  |
| `Control` |  |
| `Alt` |  |
| `LeftShift` |  |
| `RightShift` |  |
| `LeftControl` |  |
| `RightControl` |  |
| `LeftAlt` |  |
| `RightAlt` |  |
| `LeftSuper` | The key with the logo of Windows, or the command key of a Mac. |
| `RightSuper` | The key with the logo of Windows, or the command key of a Mac. |
| `Back` |  |
| `Tab` |  |
| `Enter` |  |
| `Escape` |  |
| `Space` |  |
| `Insert` |  |
| `Delete` |  |
| `Home` |  |
| `End` |  |
| `PageUp` |  |
| `PageDown` |  |
| `Left` |  |
| `Up` |  |
| `Right` |  |
| `Down` |  |
| `CapitalLock` |  |
| `NumberKeyLock` |  |
| `Scroll` |  |
| `Pause` |  |
| `PrintScreen` |  |
| `Application` |  |
| `Number0` |  |
| `Number1` |  |
| `Number2` |  |
| `Number3` |  |
| `Number4` |  |
| `Number5` |  |
| `Number6` |  |
| `Number7` |  |
| `Number8` |  |
| `Number9` |  |
| `A` |  |
| `B` |  |
| `C` |  |
| `D` |  |
| `E` |  |
| `F` |  |
| `G` |  |
| `H` |  |
| `I` |  |
| `J` |  |
| `K` |  |
| `L` |  |
| `M` |  |
| `N` |  |
| `O` |  |
| `P` |  |
| `Q` |  |
| `R` |  |
| `S` |  |
| `T` |  |
| `U` |  |
| `V` |  |
| `W` |  |
| `X` |  |
| `Y` |  |
| `Z` |  |
| `F1` |  |
| `F2` |  |
| `F3` |  |
| `F4` |  |
| `F5` |  |
| `F6` |  |
| `F7` |  |
| `F8` |  |
| `F9` |  |
| `F10` |  |
| `F11` |  |
| `F12` |  |
| `F13` |  |
| `F14` |  |
| `F15` |  |
| `F16` |  |
| `F17` |  |
| `F18` |  |
| `F19` |  |
| `F20` |  |
| `F21` |  |
| `F22` |  |
| `F23` |  |
| `F24` |  |
| `NumberPad0` |  |
| `NumberPad1` |  |
| `NumberPad2` |  |
| `NumberPad3` |  |
| `NumberPad4` |  |
| `NumberPad5` |  |
| `NumberPad6` |  |
| `NumberPad7` |  |
| `NumberPad8` |  |
| `NumberPad9` |  |
| `Multiply` |  |
| `Add` |  |
| `Subtract` |  |
| `Decimal` |  |
| `Divide` |  |
| `Semicolon` |  |
| `Plus` |  |
| `Comma` |  |
| `Minus` |  |
| `Period` |  |
| `Slash` |  |
| `Backquote` |  |
| `LeftBracket` |  |
| `Backslash` |  |
| `RightBracket` |  |
| `Quote` |  |

## KeyBinding {#keybinding}

```csharp
public readonly record struct KeyBinding
```

The key or mouse button for something, and optionally another one that does the same.

| Member | Description |
| -- | -- |
| `KeyBinding(Key Key, Key Alternative = Key.None)` | The key or mouse button for something, and optionally another one that does the same. `Key`: [`Key.None`](/nebula/api/windowing/#key) if there is none. |
| `Key Key { get; init; }` | [`Key.None`](/nebula/api/windowing/#key) if there is none. |
| `Key Alternative { get; init; }` |  |
| `implicit operator KeyBinding(Key key)` |  |

## Window {#window}

```csharp
public abstract class Window
```

A window with its input, without anything of the operating system. Each of those has its own implementation.

| Member | Description |
| -- | -- |
| `Action<Size>? Resized` | Called when the window is resized. |
| `string Title { get; }` |  |
| `WindowMode Mode { get; }` |  |
| `int Width { get; }` | Gets the width of this window. |
| `int Height { get; }` | Gets the height of this window. |
| `bool IsCursorCaptured { get; }` | Gets if the cursor is captured or not. |
| `bool IsCursorOverClient { get; }` | Gets if the cursor is currently over the client area of the window. |
| `abstract float DisplayScale { get; }` | Gets how much larger things should be on the display the window is on, as chosen in the settings of the operating system. This is 1 without a visible window, so the result is the same everywhere. |
| `abstract bool IsActive { get; }` | Gets if this is the window the user is working with, and not one of another app. |
| `abstract void SetVisible(bool value)` |  |
| `abstract void Run(Func<bool> waitForFrame, Action onFrame)` | Runs frames until [`Window.Close`](/nebula/api/windowing/#window) is called or the user closes the window. `waitForFrame`: Blocks until the next frame can start, returning false if it can't yet. This runs before input is processed, so the frame sees any that arrived during the wait. `onFrame`: Runs a frame, once there is no more input to process. |
| `abstract void ReleaseCursor()` | Releases the cursor if captured, restores to default arrow and previous position. |
| `abstract void CaptureCursor()` | Captures the cursor to the window, hides it, and stores the previous position. |
| `abstract Vector2 GetCursorPosition()` | Gets the cursor within the specified client position. |
| `abstract void SetCursorPosition(Vector2 position)` | Sets the cursor to the specified client position. |
| `abstract void SetCursorPositionCenter()` | Sets the cursor to the center of the window. |
| `void ToggleFullscreen()` | Switches between a window and covering the whole display the window is on. |
| `abstract void SetWindowMode(WindowMode mode)` |  |
| `abstract void Dispose()` |  |

## WindowMode {#windowmode}

```csharp
public enum WindowMode
```

Whether a window fills the whole screen.

| Value | Description |
| -- | -- |
| `Windowed` |  |
| `BorderlessFullscreen` |  |
