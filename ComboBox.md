This page shows the contents of the `ComboBox` class.

This panel inherits fields and functions from the `Panel` class.

## Fields

| Name | Type | Description |
|------|------|-------------|
| ComboBox.placeholder | string | Placeholder text, shown when no item has been selected yet.
| ComboBox._text | string or nil | Text from the selected item. Do not modify directly.
| ComboBox._selected | integer or nil | Index of the selected item. Do not modify directly.
| ComboBox._options | string[] | Array of items. Do not modify directly.

## Methods

#### ComboBox.OnSelect

```lua
ComboBox.OnSelect = function( index integer, item string ) ... end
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
ComboBox:AddOption( text string, shouldSelect boolean )
```

Adds a new item, and optionally selects it.

#### ComboBox:SelectOption

```lua
ComboBox:SelectOption( index integer? )
```

Selects a item by it's index. If `index` is `nil`, or the item does not exist, clear the selection instead.