This page shows the contents of the `Window` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

```lua
local window = WinGUI:Create( "Window" )
window.w = 500
window.h = 400
window.moveable = true
window.resizable = true
window.minWidth = 200
window.minHeight = 100
window:SetTitle( "Hello world!" )
window:SetCloseable( true )
window:SetMaximizable( true )
window:Center()
window:MakePopup()

window.OnResize = function()
    print( "Window has been resized to " .. window.w .. "x" .. window.h )
end

window.OnClose = function()
    print( "Window has been closed!" )
end
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| Window.moveable | boolean | Can the user move this window around?
| Window.resizable | boolean | Can the user resize this window?
| Window.minWidth | integer | Min. width the user can resize the window to.
| Window.minHeight | integer | Min. height the user can resize the window to.
| Window._maximized | boolean | Is the window maximized? Do not modify directly.
| Window._focused | boolean | Is the window focused? Do not modify directly.

## Methods

#### Window.OnClose

```lua
Window.OnClose = function() ... end
```

Called right before the window is removed.

#### Window.OnResize

```lua
Window.OnResize = function() ... end
```

Called repeatedly when the window is being resized.

#### Window:SetTitle

```lua
Window:SetTitle( title: string )
```

Set this window's title.

#### Window:SetCloseable

```lua
Window:SetCloseable( closeable: boolean )
```

Should this window show a close button?

#### Window:SetMaximizable

```lua
Window:SetMaximizable( maximizable: boolean )
```

Should this window show a minimize/maximize button?

#### Window:SetMaximized

```lua
Window:SetMaximized( maximized: boolean )
```

Set if this window should be maximized or not.

#### Window:Center()

```lua
Window:Center()
```

Put the window in the center of it's parent.

Be sure to call [WinGUI:ConfigureDesktop](https://github.com/StyledStrike/starfall-wingui/wiki/WinGUI#winguiconfiguredesktop) first, otherwise the "center" might be somewhere else.

#### Window:MakePopup()

```lua
Window:MakePopup()
```

Bring a window to the front.

#### Window:Close()

```lua
Window:Close()
```

Closes this window, removing all of it's children.

#### Window:IsBeingMoved()

```lua
boolean = Window:IsBeingMoved()
```

Is the window being moved by the user?

#### Window:IsBeingResized()

```lua
boolean = Window:IsBeingResized()
```

Is the window being resized by the user?