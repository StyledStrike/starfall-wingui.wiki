This page shows the contents of the `Panel` class.

## Fields

| Name | Type | Description |
|------|------|-------------|
| Panel.x | number | X position, relative to the parent.
| Panel.y | number | Y position, relative to the parent.
| Panel.w | number | Width.
| Panel.h | number | Height.
| Panel._id | string | Unique identifier. Do not modify directly.
| Panel._class | string | Panel classname. Do not modify directly.
| Panel._parent | Panel? | Panel parent. Do not modify directly.
| Panel._children | Panel[] or nil | This panel's children. Do not modify directly.
| Panel._visible | boolean | Is this panel visible? Do not modify directly.

## Methods

#### Panel:Setup

```lua
Panel:Setup()
```

**This can be overwritten safely on child classes.**

Called when the panel is created. 

#### Panel:Remove

```lua
Panel:Remove()
```

Marks this panel and its children for removal next frame.

#### Panel:GetAbsolutePos

```lua
number, number = Panel:GetAbsolutePos()
```

Returns the screen position of this panel.

#### Panel:ScreenToLocal

```lua
number, number = Panel:ScreenToLocal( x: number, y: number )
```

Convert a screen position to a position local to this panel.

#### Panel:Clear

```lua
Panel:Clear()
```

Removes all children of this panel.

#### Panel:InvalidateLayout

```lua
Panel:InvalidateLayout()
```

Marks this panel and its children with a invalid layout flag.

#### Panel:GetBoundsFromParent

```lua
number, number, number, number = Panel:GetBoundsFromParent()
```

Calculates the limits of this panel bounds based on its parent. Used by the `Window` class to figure out how large it can be when moving/resizing/maximizing.
Returns `minX`, `minY`, `maxX`, `maxY`.

#### Panel:SetVisible

```lua
Panel:SetVisible( visible: boolean )
```

Set if this panel should be rendered and be clickable.

#### Panel:SetDimensions

```lua
Panel:SetDimensions( x: integer, y: integer, w: integer, h: integer )
```

Set this panel's position and size. It's limited to stay inside the parent (See [`Panel:GetBoundsFromParent`](#panelgetboundsfromparent)).

#### Panel:SizeToChildren

```lua
Panel:SizeToChildren( sizeW: boolean, sizeH: boolean )
```

Set this panel's size to the total size of its children.
The `sizeW` and `sizeH` parameters are `false` by default, therefore, calling this function with no arguments will do nothing besides invalidate the layout.

#### Panel:Dock

```lua
Panel:Dock( mode: WinGUI.DOCK )
```

Fixate the panel to a certain location on it's parent. See [docking modes here](https://github.com/StyledStrike/starfall-wingui/wiki/WinGUI#winguidock).

#### Panel:DockMargin

```lua
Panel:DockMargin( left: integer, top: integer, right: integer, bottom: integer )
```

Set the margins when docking this panel.

#### Panel:DockPadding

```lua
Panel:DockPadding( left: integer, top: integer, right: integer, bottom: integer )
```

Set the padding for this panel's children.

#### Panel:PerformLayout

```lua
Panel:PerformLayout()
```

Called whenever the panel's layout needs to be updated.

#### Panel:MakePopup

```lua
Panel:MakePopup( unfocusOthers: boolean )
```

Bring a panel to the end of it's parent's children list, thus placing it in the front.

Set `unfocusOthers` to true if you want the other chldren to know they are being unfocused.

#### Panel:Render

```lua
Panel:Render( x: integer, y: integer, w: integer, h: integer )
```

**This can be overwritten safely on child classes.**

Draws the base panel. 

#### Panel:RenderPressed

```lua
Panel:RenderPressed( x: integer, y: integer, w: integer, h: integer )
```

Draws a "pressed" version of the base panel.

#### Panel:RenderInput

```lua
Panel:RenderInput( x: integer, y: integer, w: integer, h: integer, backgroundColor: Color? )
```

Draws a "text field" version of the base panel. 

#### Panel:PostRender

```lua
Panel:PostRender()
```

**This can be overwritten safely on child classes.**

Called after rendering this panel and it's children.

#### Panel:OnFocus?

```lua
Panel:OnFocus()
```

**This can be overwritten safely on child classes.**

Optional function, called when this panel (or it's parent) is focused.

#### Panel:OnUnfocus

```lua
Panel:OnUnfocus()
```

**This can be overwritten safely on child classes.**

Optional function, called when this panel (or it's parent) is unfocused.

#### Panel:OnMousePress

```lua
boolean = Panel:OnMousePress( x: integer, y: integer )
```

**This can be overwritten safely on child classes.**

Optional function, called when this panel is pressed.

Returning `true` will tell WinGUI that this panel accepted the event, and will send follow-up `Panel:OnMouseDrag` and `Panel:OnMouseRelease` events.

#### Panel:OnMouseDrag

```lua
Panel:OnMouseDrag( x: integer, y: integer )
```

**This can be overwritten safely on child classes.**

Optional function, called when the mouse moves while still being pressed, but only if you returned `true` on the `Panel:OnMousePress` event.

#### Panel:OnMouseRelease

```lua
Panel:OnMouseRelease()
```

**This can be overwritten safely on child classes.**

Optional function, called when the mouse is released, but only if you returned `true` on the `Panel:OnMousePress` event.

#### Panel:OnMouseWheel

```lua
boolean = Panel:OnMouseWheel( delta: number )
```

**This can be overwritten safely on child classes.**

Optional function, called when the mouse wheel turns. 

Returning `true` will tell WinGUI that this panel accepted the event.