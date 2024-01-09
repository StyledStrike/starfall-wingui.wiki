This page shows the contents of the `WinGUI` table that you included on your script.

## Constants

#### WinGUI.COLORS

A list of the theme colors.

| Name             | Description |
|------------------|-------------|
| COLORS.black     | Text, panel borders, check boxes.
| COLORS.white     | Panel borders and input-like panels.
| COLORS.darkGray  | Used on borders and placeholders.
| COLORS.lightGray | Used on borders.
| COLORS.primary   | Background for title bars.
| COLORS.scroll    | Background for scroll bars.

#### WinGUI.FONTS

A list of the theme fonts.

| Name        | Description |
|-------------|-------------|
| FONTS.icons | Used on icons.
| FONTS.title | Used on title bars.
| FONTS.text  | Default for everything else.

#### WinGUI.DOCK

Panel docking modes, used on [`Panel:Dock`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel#paneldock).

| Name        | Description |
|-------------|-------------|
| DOCK.NODOCK | Disables docking.
| DOCK.LEFT   | Pin the panel to the left and fill the remaining height.
| DOCK.RIGHT  | Pin the panel to the right and fill the remaining height.
| DOCK.TOP    | Pin the panel to the top and fill the remaining width.
| DOCK.BOTTOM | Pin the panel to the bottom and fill the remaining width.
| DOCK.FILL   | Fill the remaining available space.

#### WinGUI.CONTENT_ALIGN

Content alignment for labels and derivates, used on [`Label:SetContentAlignment`](https://github.com/StyledStrike/starfall-wingui/wiki/Label#labelsetcontentalignment).

| Name                        |
|-----------------------------|
| CONTENT_ALIGN.BOTTOM_LEFT
| CONTENT_ALIGN.BOTTOM_CENTER
| CONTENT_ALIGN.BOTTOM_RIGHT
| CONTENT_ALIGN.MIDDLE_LEFT
| CONTENT_ALIGN.CENTER
| CONTENT_ALIGN.MIDDLE_RIGHT
| CONTENT_ALIGN.TOP_LEFT
| CONTENT_ALIGN.TOP_CENTER
| CONTENT_ALIGN.TOP_RIGHT

## Fields

| Name | Type | Description |
|------|------|-------------|
| WinGUI.mouseX | number | The last mouse X position.
| WinGUI.mouseY | number | The last mouse Y position.
| WinGUI.mouseLeft | boolean | True if the left mouse is being pressed.
| WinGUI.registry | table<string, table> | A dictionary of the registered panel classes.
| WinGUI.instances | table<string, Panel> | A dictionary containing all panels that you've created.
| WinGUI.root | table | The parent of all panels, but not actually a panel. [See here](#about-the-root-panel)

## Methods

#### WinGUI:ConfigureDesktop

```lua
WinGUI:ConfigureDesktop( x: number, y: number, w: number, h: number )
```

Set the desktop position and size. You should call this first before trying to create windows. All this does is change position/size of the [root panel](#about-the-root-panel).

#### WinGUI:EnableScreenMode

```lua
WinGUI:EnableScreenMode( w: number?, h: number? )
```

Makes so WinGUI can work on Starfall screens, by:

- Creating a render target
- Using stencils for clipping panels
- Enabling chat input
- Rendering the desktop over the whole screen
- Calling `WinGUI:ConfigureDesktop` for you

`w` and `h` are the resolution of the desktop space (1024 x 576 by default). It's not the same as the Starfall screen's resolution, and it's limited to 1024x1024.

**This mode will persist until the chip is removed.**

#### WinGUI:SetChatInputEnabled

```lua
WinGUI:SetChatInputEnabled( enable: boolean )
```

When `true`, WinGUI will use the chat box for text input.

When `false`, WinGUI will lock the user's controls and use keys from the `inputPressed` hook to allow you to edit/navigate text. This is limited to alpha-numeric characters from the latin alphabet and a few symbols from a keyboard with a US layout.

#### WinGUI:IsValid

```lua
WinGUI:IsValid( panel: Panel )
```

Check if a panel is not nil and has not been removed yet.

#### WinGUI:Register

```lua
table = WinGUI:Register( class: string, parentClass: string? )
```

Create and register a panel table that can be instantiated later. Used to create new types of panels.

#### WinGUI:Create

```lua
Panel = WinGUI:Create( class: string, parent: Panel? )
```

Creates a panel by the specified classname. If a parent panel is not specified, it defaults to the root panel.

#### WinGUI:Remove

```lua
WinGUI:Remove( panel: Panel )
```

Marks a panel instance and its children for removal next frame.

#### WinGUI:OpenContextMenu

```lua
Panel = WinGUI:OpenContextMenu( x: integer?, y: integer?, w: integer?, h: integer? )
```

Creates a panel that is automatically removed when the mouse clicks anywhere else on the screen. When the position is omitted, the panel is created at the mouse position.

#### WinGUI:CloseContextMenu

```lua
WinGUI:CloseContextMenu()
```

Closes any existing context menu panel.

#### WinGUI:FocusOnEntry

```lua
WinGUI:FocusOnEntry( panel: TextEntry? )
```

Set the currently focused text entry panel (or derivatives).

#### WinGUI:OnKeyPress

```lua
WinGUI:OnKeyPress( key: number )
```

**Used internally. Although you can call and/or override this, you probably shouldn't.**

Called when a key was pressed. (see Starfall's `KEY` enum)

#### WinGUI:GetPanelAt

```lua
Panel? = WinGUI:GetPanelAt( x: integer, y: integer )
```

Try to find the first clickable panel under a certain position. Returns `nil` on failure.

#### WinGUI:MousePress

```lua
WinGUI:MousePress( x: integer, y: integer )
```

**Used internally. Although you can call and/or override this, you probably shouldn't.**

Handle mouse press events on panels.

#### WinGUI:MouseRelease

**Used internally. Although you can call and/or override this, you probably shouldn't.**

Handle mouse release events on panels.

#### WinGUI:OnMouseWheel

```lua
WinGUI:OnMouseWheel( delta: number, x: integer, y: integer )
```

**Used internally. Although you can call and/or override this, you probably shouldn't.**

Handle mouse wheel events on panels.

#### WinGUI:Think

**Used internally. Although you can call and/or override this, you probably shouldn't.**

Updates the mouse, keyboard and panel layouts.

#### WinGUI.PushClipping

```lua
WinGUI.PushClipping( x: integer, y: integer, w: integer, h: integer )
```

Pushes a clip to the stack, limiting the rendering to a confined space. Panels rendered while this clip is active can only be clicked if they are inside it. This will obey the bounds of the last pushed clip.

#### WinGUI.PopClipping

Restores the previous clip if it exists, otherwise disables clipping entirely. 

#### WinGUI:Think

**Used internally. Although you can call and/or override this, you probably shouldn't.**

Updates the mouse, keyboard and panel layouts.

#### WinGUI:Render

**Used internally. Although you can call and/or override this, you probably shouldn't.**

Reset render clipping, the panel draw order, then recursively renders all visible panels.

## About the root panel

Although it is the default parent for all panels created with `WinGUI:Create` without the 2nd `parent` argument, the root panel is not actually a panel, in the sense that it is not a instance of the `Panel` class.

That means it only implements the most basic functionality to work as a parent, including having a position, size, list of children and the methods `Panel:InvalidateLayout`, `Panel:GetAbsolutePos` and `Panel:ScreenToLocal`. Docking panels to it will not work correctly.