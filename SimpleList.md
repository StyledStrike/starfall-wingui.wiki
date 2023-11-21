This page shows the contents of the `SimpleList` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

Create a window and add a SimpleList with some fruit items.

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

local list = WinGUI:Create( "SimpleList", window )
list.h = 100
list:Dock( WinGUI.DOCK.TOP )

list:AddLine( "Apple" )
list:AddLine( "Orange" )
list:AddLine( "Lemon" )
list:AddLine( "Banana" )
list:AddLine( "Mango" )
list:AddLine( "Melon" )
list:AddLine( "Pear" )
list:AddLine( "Pineapple" )
list:AddLine( "Strawberry" )

list.OnSelect = function( index, item )
    print( "Index: ", index, "Fruit: ", item )
end
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| SimpleList._rows | string[] | Array of items. Do not modify directly.
| SimpleList._selected | integer or nil | Index of the selected item. Do not modify directly.

## Methods

#### SimpleList.OnSelect

```lua
SimpleList.OnSelect = function( index: integer, item: string ) ... end
```

**This can be overwritten safely.**

Called when a item is selected.

#### SimpleList:Clear

```lua
SimpleList:Clear()
```

Clears the selection and removes all items.

#### SimpleList:AddLine

```lua
SimpleList:AddLine( text: string, shouldSelect: boolean )
```

Adds a new item, and optionally selects it.

#### SimpleList:SelectLine

```lua
SimpleList:SelectLine( index: integer? )
```

Selects a item by it's index. If `index` is `nil`, or the item does not exist, clear the selection instead.