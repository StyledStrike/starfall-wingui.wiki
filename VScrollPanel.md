This page shows the contents of the `VScrollPanel` class.

This panel inherits fields and functions from the `Panel` class.

## Important note

You should always use the method `VScrollPanel:Add` to add child panels to this. After you're done, call `VScrollPanel:SizeToChildren` to correct the `VScrollPanel`'s canvas size.

## Fields

| Name | Type | Description |
|------|------|-------------|
| VScrollPanel._canvas | Panel | The "canvas" panel, where all children panels go. Do not modify directly.
| VScrollPanel._vbar | VScrollBar | The vertical scroll bar panel. Do not modify directly.

## Methods

#### VScrollPanel:Add

```lua
Panel = VScrollPanel:Add( class string )
```

Create a panel inside of the scroll area.

Internally, this calls `WinGUI:Create` while using the scroll panel's `_canvas` as the parent.


#### VScrollPanel:SizeToChildren

```lua
VScrollPanel:SizeToChildren()
```

Make the scroll panel's `_canvas` size the same as it's children.