This page shows the contents of the `VScrollBar` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Fields

| Name | Type | Description |
|------|------|-------------|
| VScrollBar.offset | number | Offset/scroll position
| VScrollBar.isDragging | boolean | Is the scroll grip being held?

## Methods

#### VScrollBar.OnScroll

```lua
VScrollBar.OnScroll = function( offset: number ) ... end
```

**This can be overwritten safely.**

Called when the scroll position changes. Depends on the size of the canvas.

#### VScrollBar:SetCanvas

```lua
VScrollBar:SetCanvas( viewSize: number, canvasSize: number )
```

Configure how large the canvas is, and it's viewing window.

`canvasSize` is the total area that can be scrolled over, and `viewSize` is only the area we can see.

#### VScrollBar:SetScroll

```lua
VScrollBar:SetScroll( offset: number )
```

Set and validate the scroll position.