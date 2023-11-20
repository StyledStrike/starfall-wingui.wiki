This page shows the contents of the `Button` class.

This panel inherits fields and functions from the [`Label`](https://github.com/StyledStrike/starfall-wingui/wiki/Label) class.

## Example

Create a window and add a button to it.

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

local button = WinGUI:Create( "Button", window )
button.text = "Click me!"
button:Dock( WinGUI.DOCK.TOP )

-- listen to click events
button.OnClick = function()
    print( "I was clicked!" )
end
```

## Methods

#### Button.OnClick

```lua
Button.OnClick = function() ... end
```

**This can be overwritten safely.**

Optional function, called when the button is clicked.