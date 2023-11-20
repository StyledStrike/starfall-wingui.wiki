This page shows the contents of the `CheckBox` class.

This panel inherits fields and functions from the [`Label`](https://github.com/StyledStrike/starfall-wingui/wiki/Label) class.

## Example

Create a window and add a check box to it.

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

local checkbox = WinGUI:Create( "CheckBox", window )
checkbox.text = "Check me!"
checkbox:Dock( WinGUI.DOCK.TOP )

-- listen to value change events
checkbox.OnChange = function( checked )
    print( checked and "I now checked!" or "I now unchecked!" )
end
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| CheckBox.value | boolean | Is it checked?

## Methods

#### CheckBox.OnChange

```lua
CheckBox.OnChange = function( isChecked: boolean ) ... end
```

**This can be overwritten safely.**

Optional function, called when the checkbox is check/unchecked by the user.