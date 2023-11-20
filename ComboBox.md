This page shows the contents of the `ComboBox` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

Create a window and add a ComboBox with some fruit options.

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

local combo = WinGUI:Create( "ComboBox", window )
combo.placeholder = "Select a fruit..."
combo:Dock( WinGUI.DOCK.TOP )

combo:AddOption( "Apple" )
combo:AddOption( "Orange" )
combo:AddOption( "Lemon" )
combo:AddOption( "Banana" )
combo:AddOption( "Mango" )

combo.OnSelect = function( index, item )
    print( "Index: ", index, "Fruit: ", item )
end
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| ComboBox.placeholder | string | Placeholder text, shown when no item has been selected yet.
| ComboBox.textColor | Color | Color of the selected item's text.
| ComboBox.backgroundColor | Color | Background color.
| ComboBox._text | string or nil | Text from the selected item. Do not modify directly.
| ComboBox._selected | integer or nil | Index of the selected item. Do not modify directly.
| ComboBox._options | string[] | Array of items. Do not modify directly.

## Methods

#### ComboBox.OnSelect

```lua
ComboBox.OnSelect = function( index: integer, item: string ) ... end
```

**This can be overwritten safely.**

Optional function, called when a item is selected.

#### ComboBox:Clear

```lua
ComboBox:Clear()
```

Clears the selection and removes all items.

#### ComboBox:AddOption

```lua
ComboBox:AddOption( text: string, shouldSelect: boolean )
```

Adds a new item, and optionally selects it.

#### ComboBox:SelectOption

```lua
ComboBox:SelectOption( index: integer? )
```

Selects a item by it's index. If `index` is `nil`, or the item does not exist, clear the selection instead.