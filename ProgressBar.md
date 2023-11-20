This page shows the contents of the `ProgressBar` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

Create a window with a progress bar, then use a think hook to constantly change it's value.

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

local bar = WinGUI:Create( "ProgressBar", window )
bar:Dock( WinGUI.DOCK.TOP )

hook.add( "think", "TestProgressBar", function()
    bar.value = math.abs( math.sin( timer.realtime() ) )
end )
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| ProgressBar.value | number | Progress value, between 0 and 1.