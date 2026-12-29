+++
title = 'Nebula.UI'
url = '/nebula/api/ui/'
summary = '''[`Align`](/nebula/api/ui/#align), [`Anchor`](/nebula/api/ui/#anchor), [`ButtonKind`](/nebula/api/ui/#buttonkind), [`ButtonOptions`](/nebula/api/ui/#buttonoptions), [`CornerRadius`](/nebula/api/ui/#cornerradius), [`DebugTableBuilder`](/nebula/api/ui/#debugtablebuilder), [`Direction`](/nebula/api/ui/#direction), [`ElementScope`](/nebula/api/ui/#elementscope), [`ElementStyle`](/nebula/api/ui/#elementstyle), [`Floating`](/nebula/api/ui/#floating), [`Font`](/nebula/api/ui/#font), [`Icon`](/nebula/api/ui/#icon), [`ImageRegion`](/nebula/api/ui/#imageregion), [`Padding`](/nebula/api/ui/#padding), [`Size`](/nebula/api/ui/#size), [`TextField`](/nebula/api/ui/#textfield), [`TextStyle`](/nebula/api/ui/#textstyle), [`TextureRef`](/nebula/api/ui/#textureref), [`Transition`](/nebula/api/ui/#transition), [`UIColor`](/nebula/api/ui/#uicolor), [`UIContext`](/nebula/api/ui/#uicontext), [`UIId`](/nebula/api/ui/#uiid), [`UIImage`](/nebula/api/ui/#uiimage), [`UIText`](/nebula/api/ui/#uitext), [`UITextWriter`](/nebula/api/ui/#uitextwriter), [`UITheme`](/nebula/api/ui/#uitheme)'''
+++

## Align {#align}

```csharp
public enum Align : byte
```

Where the content of an element is if there is more space than it needs. The start is at the left or top.

| Value | Description |
| -- | -- |
| `Start` |  |
| `Center` |  |
| `End` |  |

## Anchor {#anchor}

```csharp
public enum Anchor : byte
```

A point of an element.

| Value | Description |
| -- | -- |
| `TopLeft` |  |
| `Left` |  |
| `BottomLeft` |  |
| `Top` |  |
| `Center` |  |
| `Bottom` |  |
| `TopRight` |  |
| `Right` |  |
| `BottomRight` |  |

## ButtonKind {#buttonkind}

```csharp
public enum ButtonKind : byte
```

What a button looks like.

| Value | Description |
| -- | -- |
| `Normal` |  |
| `Primary` | What most players want to press, there should only be one of them. |
| `Negative` | For what can't be undone. |
| `Flat` | Only visible around the cursor, such as for the items of a list. |

## ButtonOptions {#buttonoptions}

```csharp
public record struct ButtonOptions
```

How a button differs from a normal one. Everything is optional.

| Member | Description |
| -- | -- |
| `ButtonKind Kind { get; set; }` |  |
| `Size Width { get; set; }` |  |
| `Align Align { get; set; }` | Where the text is if the button is wider than it. |
| `Icon? Icon { get; set; }` |  |
| `bool IsSelected { get; set; }` | Whether it's the chosen one of several. |
| `bool IsDisabled { get; set; }` | Whether it can't be pressed. |

## CornerRadius {#cornerradius}

```csharp
public readonly record struct CornerRadius
```

How round the corners of an element are. A number is converted to the same for all of them.

| Member | Description |
| -- | -- |
| `CornerRadius(float TopLeft, float TopRight, float BottomLeft, float BottomRight)` | How round the corners of an element are. A number is converted to the same for all of them. |
| `float TopLeft { get; init; }` |  |
| `float TopRight { get; init; }` |  |
| `float BottomLeft { get; init; }` |  |
| `float BottomRight { get; init; }` |  |
| `static CornerRadius Full { get; }` | Enough for the sides to be half a circle, no matter how large it is. |
| `static CornerRadius Left(float radius)` |  |
| `static CornerRadius Right(float radius)` |  |
| `implicit operator CornerRadius(float all)` |  |

## DebugTableBuilder {#debugtablebuilder}

```csharp
public readonly struct DebugTableBuilder
```

A table with the name and value of settings, for debug windows. Dispose it at the end.

| Member | Description |
| -- | -- |
| `DebugTableBuilder()` |  |
| `DebugTableBuilder(bool isLocal = true)` |  |
| `void Dispose()` |  |
| `bool AddRowColor(ReadOnlySpan<byte> label, ref Vector3 vector, bool disabled = false)` |  |
| `bool AddRowVector3(ReadOnlySpan<byte> label, ref Vector3 vector, bool disabled = false)` |  |
| `bool AddRowFloat(ReadOnlySpan<byte> label, ref float value, bool disabled = false)` |  |
| `bool AddRowInt(ReadOnlySpan<byte> label, ref uint value, bool disabled = false)` |  |
| `bool AddRowInt(ReadOnlySpan<byte> label, ref int value, bool disabled = false)` |  |
| `void AddRowText(ReadOnlySpan<byte> label, ReadOnlySpan<byte> value, bool disabled = false)` |  |
| `bool AddRowCheckBox(ReadOnlySpan<byte> label, ref bool boolean, bool disabled = false)` |  |
| `bool AddRowCombo(ReadOnlySpan<byte> label, ReadOnlySpan<byte> itemsSepByZeros, ref int selection, bool disabled = false)` |  |

## Direction {#direction}

```csharp
public enum Direction : byte
```

Which way the elements within another one are lined up.

| Value | Description |
| -- | -- |
| `Right` |  |
| `Down` |  |

## ElementScope {#elementscope}

```csharp
public readonly ref struct ElementScope
```

Everything that is added until this is disposed is within the element.

| Member | Description |
| -- | -- |
| `void Dispose()` |  |

## ElementStyle {#elementstyle}

```csharp
public record struct ElementStyle
```

The size, layout and look of an element. Everything is optional.

| Member | Description |
| -- | -- |
| `Size Width { get; set; }` |  |
| `Size Height { get; set; }` |  |
| `Padding Padding { get; set; }` |  |
| `ushort Gap { get; set; }` | The space between the elements in it. |
| `Direction Direction { get; set; }` |  |
| `Align AlignX { get; set; }` |  |
| `Align AlignY { get; set; }` |  |
| `UIColor Background { get; set; }` |  |
| `UIColor BorderColor { get; set; }` |  |
| `Padding Border { get; set; }` | The width of the border on each side, there is none by default. |
| `CornerRadius CornerRadius { get; set; }` |  |
| `UIImage? Image { get; set; }` | Shown behind its content, stretched to its size. |
| `float AspectRatio { get; set; }` | How much wider than high it is, to only set one of the two. 0 for no fixed ratio. |
| `ushort LinesBetween { get; set; }` | How wide the lines between the elements in it are, in the color of the border. They are in the middle of the [`ElementStyle.Gap`](/nebula/api/ui/#elementstyle), and there are none by default. |
| `float? Opacity { get; set; }` | How visible it is together with everything in it, 1 by default. |
| `Transition? Transition { get; set; }` | Lets it fade in once it's added and fade out once it's no longer added, together with everything in it. Can only be used for elements with an id. By default, only panels that come and go have one. |
| `byte Shadow { get; set; }` | How far a soft shadow reaches around it. |
| `byte InnerShadow { get; set; }` | How far a soft shadow reaches into it, which makes it look deeper than what is around it. |
| `bool IsLit { get; set; }` | Whether the cursor lights it up when it gets close. |
| `bool IsReflective { get; set; }` | Whether light reflects off its border a bit, like off the edge of glass. It's always stronger with a [`ElementStyle.Shadow`](/nebula/api/ui/#elementstyle). |
| `bool IsFrosted { get; set; }` | Blurs the game behind its background, like frosted glass. This is only visible if the background is transparent, and hides other elements that are behind it. |
| `Floating? Floating { get; set; }` | Puts it on top of others instead of next to them. |
| `bool IsClipped { get; set; }` | Cuts off what doesn't fit into it. |

## Floating {#floating}

```csharp
public readonly record struct Floating
```

Puts an element on top of others, without taking up any space between them.

| Member | Description |
| -- | -- |
| `Floating(Anchor Target, Anchor Self)` | Puts an element on top of others, without taking up any space between them. `Target`: Where it's attached to on the window, or on another element. `Self`: Which point of itself is there. |
| `Anchor Target { get; init; }` | Where it's attached to on the window, or on another element. |
| `Anchor Self { get; init; }` | Which point of itself is there. |
| `Vector2 Offset { get; init; }` |  |
| `UIId? AttachedTo { get; init; }` | Another element that it's attached to, such as for a marker next to something. That has to be added before this one. |
| `bool IsAttachedToParent { get; init; }` | Whether it's attached to the element it's in, rather than the window. |
| `short Layer { get; init; }` | Those with a higher one are on top. |
| `bool IsClickThrough { get; init; }` | Whether what is below can still be hovered and pressed. |
| `bool IsClipped { get; init; }` | Whether it's cut off together with the element it's in, such as when that is scrolled. |
| `static Floating At(Anchor anchor)` | At the same point of the window, such as in a corner or the center. |

## Font {#font}

```csharp
public class Font : IAsset
```

The characters of a font as textures, in a single size.

| Member | Description |
| -- | -- |
| `static Handle<Font> Default { get; }` |  |
| `required string Label { get; init; }` | Gets the readable label for this asset. |
| `required Handle<GpuTexture>[] TexturePages { get; init; }` |  |
| `required int FontSize { get; init; }` |  |
| `required int LineHeight { get; init; }` |  |
| `required int AtlasWidth { get; init; }` |  |
| `required int AtlasHeight { get; init; }` |  |
| `required IDictionary<char, Font.FontCharacter> Characters { get; init; }` |  |
| `required IDictionary<ValueTuple<char, char>, int> Kerning { get; init; }` | How much closer certain letters are to each other, or further apart. Such as "AV", which would have a gap otherwise. |
| `void Destroy()` | Called when this specific instance of the asset is destroyed. |

## Font.FontCharacter {#font-fontcharacter}

```csharp
public readonly record struct Font.FontCharacter
```

Represents an individual character in a font

| Member | Description |
| -- | -- |
| `int X { get; init; }` |  |
| `int Y { get; init; }` |  |
| `int Width { get; init; }` |  |
| `int Height { get; init; }` |  |
| `int OffsetX { get; init; }` |  |
| `int OffsetY { get; init; }` |  |
| `int AdvanceX { get; init; }` |  |
| `int Page { get; init; }` |  |
| `int Channel { get; init; }` |  |

## Icon {#icon}

```csharp
public enum Icon
```

Simple symbols that are sharp at any size. The values have to match the shader.

| Value | Description |
| -- | -- |
| `Check` |  |
| `ChevronDown` |  |
| `ChevronUp` |  |
| `Cross` |  |
| `ChevronLeft` |  |
| `ChevronRight` |  |

## ImageRegion {#imageregion}

```csharp
public readonly record struct ImageRegion
```

A part of a texture in pixels, from its top left corner.

| Member | Description |
| -- | -- |
| `ImageRegion(int X, int Y, int Width, int Height)` | A part of a texture in pixels, from its top left corner. |
| `int X { get; init; }` |  |
| `int Y { get; init; }` |  |
| `int Width { get; init; }` |  |
| `int Height { get; init; }` |  |

## Padding {#padding}

```csharp
public readonly record struct Padding
```

The space between the edges of an element and its content. A number is converted to the same on all sides.

| Member | Description |
| -- | -- |
| `Padding(ushort Left, ushort Top, ushort Right, ushort Bottom)` | The space between the edges of an element and its content. A number is converted to the same on all sides. |
| `Padding(ushort horizontal, ushort vertical)` |  |
| `ushort Left { get; init; }` |  |
| `ushort Top { get; init; }` |  |
| `ushort Right { get; init; }` |  |
| `ushort Bottom { get; init; }` |  |
| `implicit operator Padding(ushort all)` |  |

## Size {#size}

```csharp
public readonly record struct Size
```

How wide or high an element is. A number is converted to a fixed size, and the default is as large as its content.

| Member | Description |
| -- | -- |
| `static Size Fit { get; }` | As large as the content. |
| `static Size Grow { get; }` | Takes up the space that is left, shared with other elements that do. |
| `static Size Fixed(float size)` |  |
| `static Size FitBetween(float min, float max)` | As large as the content, within limits. |
| `static Size GrowBetween(float min, float max)` | Takes up the space that is left, within limits. |
| `static Size Fraction(float fraction)` | A part of the element it's in. `fraction`: From 0 to 1. |
| `implicit operator Size(float size)` |  |

## TextField {#textfield}

```csharp
public sealed class TextField
```

The text of a [`UIContext.TextField`](/nebula/api/ui/#uicontext).

Only takes characters of the default font, which are those of ASCII. This also means that each is a single byte.

| Member | Description |
| -- | -- |
| `TextField(int maxLength)` | The text of a [`UIContext.TextField`](/nebula/api/ui/#uicontext). Only takes characters of the default font, which are those of ASCII. This also means that each is a single byte. `maxLength`: How many characters fit into it. |
| `bool IsActive { get; set; }` | Whether the player is typing into it. Set this to start without them having to press it, or to end it. |
| `ReadOnlySpan<byte> Text { get; }` | What has been typed, as UTF-8. |
| `void SetText(ReadOnlySpan<char> text)` | Replaces the text, such as with what was saved before. Characters that can't be shown or don't fit are left out. |
| `void Clear()` |  |

## TextStyle {#textstyle}

```csharp
public record struct TextStyle
```

What a text looks like. Everything is optional, and comes from the theme by default.

| Member | Description |
| -- | -- |
| `ushort Size { get; set; }` | The height of a line, 0 for the one of the theme. |
| `UIColor? Color { get; set; }` |  |
| `ushort LetterSpacing { get; set; }` | Additional space after each letter. |
| `ushort LineHeight { get; set; }` | How far apart the lines are, 0 for as close as they fit. More than the [`TextStyle.Size`](/nebula/api/ui/#textstyle) makes long texts easier to read. |
| `Align Align { get; set; }` | Where shorter lines are if there are several. |
| `bool IsUnwrapped { get; set; }` | Whether it only has the lines that are in the text, instead of new ones where it doesn't fit. |
| `Handle<Font>? Font { get; set; }` | Null for the default font. |

## TextureRef {#textureref}

```csharp
public readonly struct TextureRef
```

A texture for ImGui, as either a handle or a descriptor.

| Member | Description |
| -- | -- |
| `void* Pointer { get; }` |  |
| `bool IsDescriptor { get; }` |  |
| `bool IsHandle { get; }` |  |
| `uint Value { get; }` | Payload bits (type bit stripped). |
| `uint PackedValue { get; }` | Full packed value (type + payload). |
| `static TextureRef FromRaw(GpuTexture texture)` |  |
| `static TextureRef FromHandle(Handle<GpuTexture> handle)` |  |
| `static TextureRef FromPointer(void* pointer)` |  |

## Transition {#transition}

```csharp
public readonly record struct Transition
```

How an element appears and disappears, instead of doing so at once. It only has to be added or left out as usual.

| Member | Description |
| -- | -- |
| `Transition(Vector2 Offset = default)` | How an element appears and disappears, instead of doing so at once. It only has to be added or left out as usual. `Offset`: How far away it comes from and goes to while it fades. |
| `Vector2 Offset { get; init; }` | How far away it comes from and goes to while it fades. |
| `float? Duration { get; init; }` | How long it takes in seconds, null for the one of the theme. |
| `static Transition None { get; }` | For panels that should be there at once. |

## UIColor {#uicolor}

```csharp
public readonly record struct UIColor
```

A color with everything from 0 to 255, as in most tools.

| Member | Description |
| -- | -- |
| `UIColor(float R, float G, float B, float A = 255f)` | A color with everything from 0 to 255, as in most tools. |
| `float R { get; init; }` |  |
| `float G { get; init; }` |  |
| `float B { get; init; }` |  |
| `float A { get; init; }` |  |
| `static UIColor White { get; }` |  |
| `static UIColor Black { get; }` |  |
| `static UIColor Transparent { get; }` |  |
| `static UIColor FromHex(uint rgb)` | `rgb`: Such as 0x7A4CF0. |
| `UIColor WithOpacity(float opacity)` | `opacity`: From 0 to 1. |
| `static UIColor Lerp(UIColor from, UIColor to, float amount)` |  |

## UIContext {#uicontext}

```csharp
public sealed class UIContext
```

Everything that is shown on top of the game. It's described again in every frame, between [`UIContext.BeginFrame`](/nebula/api/ui/#uicontext) and [`UIContext.EndFrame`](/nebula/api/ui/#uicontext), so there is nothing to keep up to date.

Elements react to where they were in the last frame, as it's only known at the end where they are.

| Member | Description |
| -- | -- |
| `UIContext(NebulaEngine engine)` | Creates one that draws to the engine's surface. There should only be one, as the last one gets the keys. |
| `UITheme Theme { get; set; }` | The colors and sizes of everything. It can change at any time. |
| `Vector2 ReferenceSize { get; set; }` | The window size the UI is designed for. In others it's scaled to take up the same part of the window. |
| `float Scale { get; }` | How many pixels one unit of the layout is, for the current window size. |
| `Vector2? CursorOverride { get; set; }` | Where the cursor is in pixels instead of at the mouse, such as for a screenshot. |
| `bool IsHovered { get; }` | Whether the element that is being added is below the cursor. |
| `bool UsesMouse { get; }` | Whether the mouse is meant for the UI, so the game should ignore its buttons and wheel. This is while the cursor is on something visible. While a button is held it stays with where it was pressed, so dragging the camera can go across a panel, and dragging a slider can leave it. Only changes with a frame of the UI, so there has to be one even if nothing is in it. |
| `bool IsPopupOpen { get; }` | Whether there is a list to choose from on top of the others. The escape key closes it. |
| `bool Button(UIText text, in ButtonOptions options = default)` | Adds a button that is recognized by its text, so there can't be another one with the same. Returns: Whether it was just pressed. |
| `bool Button(UIId id, UIText text, in ButtonOptions options = default)` | Adds a button. `id`: Must be different from every other element. Returns: Whether it was just pressed. |
| `bool Toggle(UIId id, UIText text, ref bool isOn)` | Adds a switch with a text next to it, which is at the right side if there is more space. `id`: Must be different from every other element. Returns: Whether it was just changed. |
| `bool Checkbox(UIId id, UIText text, ref bool isChecked)` | Adds a box that can be checked, with a text next to it. `id`: Must be different from every other element. Returns: Whether it was just changed. |
| `bool RadioGroup(UIId id, ReadOnlySpan<string> options, ref int selected)` | Adds a round mark for each option, below each other. Only one of them can be selected. `id`: Must be different from every other element. `selected`: The index of the option. Returns: Whether another one was just selected. |
| `bool Slider(UIId id, ref float value, float min, float max, float step = 0f)` | Adds a track with a knob to drag, or to move with the left and right keys. It takes up the width that is left. `id`: Must be different from every other element. `step`: Which values it can have, 0 for all of them. Returns: Whether it was just changed. |
| `void ProgressBar(float fraction, UIColor? color = default)` | Adds a bar that is filled up to a point. It takes up the width that is left. `fraction`: From 0 to 1. `color`: Null for the accent color. |
| `ElementScope RadialProgress(float fraction, float size, UIColor? color = default)` | Adds a ring that is filled up to a point, such as for the time until something can be used again. Everything that is added until the result is disposed is in its center. `fraction`: From 0 to 1. `color`: Null for the accent color. |
| `bool Stepper(UIId id, ReadOnlySpan<string> options, ref int selected)` | Adds a field with the selected option, which the arrows at its sides change to the one before or after it. The left and right keys do the same. For a few options that have an order, a [`UIContext.Dropdown`](/nebula/api/ui/#uicontext) is better for more. `id`: Must be different from every other element. `selected`: The index of the option. Returns: Whether another one was just selected. |
| `bool Tabs(UIId id, ReadOnlySpan<string> tabs, ref int selected)` | Adds buttons next to each other, of which one is always selected. `id`: Must be different from every other element. `selected`: The index of the tab. Returns: Whether another one was just selected. |
| `void BeginFrame()` | Starts with an empty window. |
| `void EndFrame(GpuTexture surfaceTexture)` | Draws everything that was added since [`UIContext.BeginFrame`](/nebula/api/ui/#uicontext). |
| `void Dispose()` |  |
| `void ClosePopup()` |  |
| `bool Dropdown(UIId id, ReadOnlySpan<string> options, ref int selected)` | Adds a field with the selected option, which opens a list of all of them. It takes up the width that is left. `id`: Must be different from every other element. `selected`: The index of the option. Returns: Whether another one was just selected. |
| `ElementScope Element(in ElementStyle style)` | Adds an element with nothing but what the style says. Everything that is added until the result is disposed is within it. |
| `ElementScope Element(UIId id, in ElementStyle style)` | Adds an element with nothing but what the style says. Everything that is added until the result is disposed is within it. |
| `void Text(UIText text, in TextStyle style = default)` | Adds a text in the color and size of the theme. |
| `void Text(ref UITextWriter text, in TextStyle style = default)` | Adds a text with values in it, without creating a string. |
| `void Title(UIText text)` | Adds a large text, for the name of a menu. |
| `void Heading(UIText text)` | Adds a text that is a bit larger than others. |
| `void GroupLabel(UIText text)` | Adds a small text for what is below it, usually in upper case. |
| `void Hint(UIText text)` | Adds a small text that isn't as important as the others. |
| `void Hint(ref UITextWriter text)` | Adds a small text with values in it, without creating a string. |
| `void Image(in UIImage image, Size width, Size height, CornerRadius cornerRadius = default)` | Adds an image that covers the given size. For something on top of it, use [`ElementStyle.Image`](/nebula/api/ui/#elementstyle). |
| `void Icon(Icon icon, float size, UIColor? color = default)` | `color`: Null for the one of text. |
| `void Spacer()` | Takes up the space that is left, to push what comes after it to the end. |
| `void Separator()` | Adds a thin line from one side to the other. |
| `void Focus(UIId id)` | Lets the keys be used for a control, as if the player had moved to it. It has to be there in the next frame. |
| `bool KeyButton(UIId id, ref Key key)` | Adds a button that shows a key. Once it's pressed, the next key or mouse button replaces it. Escape keeps the old one. `id`: Must be different from every other element. Returns: Whether another one was just chosen. |
| `void Notify(string text, UIColor? color = default, float duration = 4f)` | Shows a short message in the corner of the window for a while. This can be called at any time and not only within a frame, and only once for each message. `color`: Of the line next to it, null for the accent color. `duration`: In seconds. |
| `ElementScope Panel(UIId id, in ElementStyle style = default)` | Adds a solid background for something that stays, such as a menu. The style can replace any part of its look. |
| `ElementScope FrostPanel(UIId id, in ElementStyle style = default)` | Adds a background like frosted glass, for something that comes and goes or that is on top of the game. Only the game is visible through it, and not other elements. The style can replace any part of its look. It fades in and out, except in another panel. What is in there is often replaced by something else, such as with tabs, and both would be visible at the same place. |
| `ElementScope Well(UIId id, in ElementStyle style = default)` | Adds a background that is a bit deeper than what it's in, for things that belong together. The style can replace any part of its look. With a small padding the corners of the controls in it follow its own. |
| `ElementScope Dialog(UIId id, in ElementStyle style = default)` | Adds a panel to the center of the window, and blocks everything behind it. The arrow keys move between its controls. |
| `ElementScope ScrollArea(UIId id, in ElementStyle style)` | Adds an area that can be scrolled with the wheel if there is more in it than fits. `style`: Without a height it's as high as its content, so it never has to scroll. |
| `ElementScope Section(UIId id, UIText title, ref bool isOpen, out bool isVisible)` | Adds a row with a title that opens and closes what is below it when it's pressed. That is everything that is added until the result is disposed, below each other. `id`: Must be different from every other element. `isVisible`: Whether to add anything. This is still the case for a moment after it was closed. |
| `void Tooltip(UIId target, UIText text)` | Shows a text at the cursor once it has been over an element for a moment. `target`: The element it's about. Can be before or after it. |
| `bool TextField(UIId id, TextField field, UIText placeholder = default)` | Adds a single line of text to type into. This starts when it's pressed or reached with the keys, or when the app makes it [`TextField.IsActive`](/nebula/api/ui/#textfield). It ends with Enter, Escape, or when something else is used. `id`: Must be different from every other element. `placeholder`: Shown while it's empty and not active. Returns: Whether typing just ended with Enter. |

## UIId {#uiid}

```csharp
public readonly record struct UIId
```

Recognizes an element in the next frame, so every one needs its own. A UTF-8 literal is converted to one.

Only a number, so the text isn't kept.

| Member | Description |
| -- | -- |
| `UIId(ReadOnlySpan<byte> name, int index = 0)` | `index`: For several with the same name, such as in a list. |
| `UIId GetChild(int index)` | Gets one for something within this element. |
| `UIId GetChild(ReadOnlySpan<byte> name)` | Gets one for something within this element. |
| `implicit operator UIId(ReadOnlySpan<byte> name)` |  |

## UIImage {#uiimage}

```csharp
public readonly record struct UIImage
```

A texture and how it's shown. A texture is converted to one that shows all of it.

Parts of the texture are in its own pixels, so they stay the same no matter how large it's on the screen.

| Member | Description |
| -- | -- |
| `UIImage(TextureRef Texture)` | A texture and how it's shown. A texture is converted to one that shows all of it. Parts of the texture are in its own pixels, so they stay the same no matter how large it's on the screen. |
| `TextureRef Texture { get; init; }` |  |
| `UIColor? Tint { get; init; }` | What its colors are multiplied with, such as to use a white icon in the color of the text. |
| `ImageRegion Region { get; init; }` | Which part of the texture is shown, such as one of many icons in it. All of it by default. |
| `Padding Borders { get; init; }` | How wide the borders are on each side, for the frame of a panel. They keep their size, and only what is between them is stretched. Corners are not cut off to be round then, as they are part of the image. |
| `float BorderScale { get; init; }` | How large a pixel of the borders is on the screen. |
| `implicit operator UIImage(TextureRef texture)` |  |
| `implicit operator UIImage(Handle<GpuTexture> texture)` |  |

## UIText {#uitext}

```csharp
public readonly ref struct UIText
```

A text of either kind. It's copied, so it only has to be valid while it's passed on.

| Member | Description |
| -- | -- |
| `bool IsEmpty { get; }` |  |
| `implicit operator UIText(ReadOnlySpan<byte> utf8)` |  |
| `implicit operator UIText(ReadOnlySpan<char> utf16)` |  |
| `implicit operator UIText(string text)` |  |

## UITextWriter {#uitextwriter}

```csharp
public readonly ref struct UITextWriter
```

Writes an interpolated string for [`UIContext.Text`](/nebula/api/ui/#uicontext), created by the compiler.

Numbers and texts leave nothing for the garbage collector, also in debug builds. Numbers look the same in every culture, as the signs of some aren't in the default font.

| Member | Description |
| -- | -- |
| `UITextWriter(int literalLength, int formattedCount, UIContext ui)` |  |
| `void AppendLiteral(string value)` |  |
| `void AppendFormatted(string? value)` |  |
| `void AppendFormatted(ReadOnlySpan<char> value)` |  |
| `void AppendFormatted(ReadOnlySpan<byte> value)` |  |
| `void AppendFormatted(bool value)` |  |
| `void AppendFormatted<T>(T value, ReadOnlySpan<char> format = default)` | Writes a number. The constraint is what keeps it from being boxed, a cast would only do so in optimized code. |
| `void AppendFormatted(object? value)` | Writes anything else, such as an enum. This creates a string. |

## UITheme {#uitheme}

```csharp
public sealed record UITheme
```

The colors and sizes of everything. The looks are inspired by the materials of Tokamak: https://nicco.love/tokamak/design

Pastel is for what stays, with wells in it for groups and input. Frost is for what comes and goes on top of something else. Glaze is for what can be pressed, and a veil hides what is behind something important.

| Member | Description |
| -- | -- |
| `required UIColor Accent { get; init; }` |  |
| `UIColor TextOnAccent { get; init; }` | For text on top of the accent color. |
| `required UIColor Text { get; init; }` |  |
| `required UIColor MutedText { get; init; }` |  |
| `required UIColor Pastel { get; init; }` |  |
| `required UIColor Well { get; init; }` |  |
| `required UIColor Frost { get; init; }` |  |
| `required UIColor Glaze { get; init; }` |  |
| `required UIColor HoveredGlaze { get; init; }` |  |
| `required UIColor PressedGlaze { get; init; }` |  |
| `required UIColor Veil { get; init; }` |  |
| `required UIColor Hairline { get; init; }` | The thin lines around and between everything. |
| `required UIColor GlazeBorder { get; init; }` |  |
| `required UIColor Light { get; init; }` | What the cursor lights up everything with that can be pressed. |
| `UIColor Positive { get; init; }` |  |
| `UIColor Warning { get; init; }` |  |
| `UIColor Negative { get; init; }` |  |
| `ushort TitleSize { get; init; }` |  |
| `ushort HeadingSize { get; init; }` |  |
| `ushort TextSize { get; init; }` |  |
| `ushort SmallTextSize { get; init; }` |  |
| `float PanelRadius { get; init; }` | Of panels, those of what is in them are smaller. |
| `float ControlRadius { get; init; }` |  |
| `float FadeDuration { get; init; }` | How long it takes to change a color in seconds. |
| `float MoveDuration { get; init; }` | How long it takes to move something in seconds. |
| `float TransitionDuration { get; init; }` | How long it takes for something to appear or disappear in seconds. |
| `static UITheme CreateDark(UIColor accent)` | Dark surfaces with a hint of a color. |
