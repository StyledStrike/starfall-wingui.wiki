This page shows the contents of the `PropertySheet` class.

This panel inherits fields and functions from the `Panel` class.

## Fields

| Name | Type | Description |
|------|------|-------------|
| PropertySheet._tabs | table[] | Array of tables, each containing the keys `label` and `w` for the tab width. Do not modify directly.
| PropertySheet._panels | Panel[] | Array of panels. Do not modify directly.
| PropertySheet._currentTab | integer | Index of the selected tab. Do not modify directly.

## Methods

#### PropertySheet.OnSwitchTab

```lua
PropertySheet.OnSwitchTab = function( index integer, panel Panel ) ... end
```

Called after switching tabs.

#### PropertySheet:Clear

```lua
PropertySheet:Clear()
```

Wipes everything, removes all tabs and their panels.

#### PropertySheet:AddTab

```lua
Panel = PropertySheet:AddTab( label string )
```

Adds a new tab, and returns the panel associated with it.

Then, you can add child panels to said panel, or even remove a tab later with `PropertySheet:CloseTabByPanel( panel )`

#### PropertySheet:SelectTabByIndex

```lua
PropertySheet:SelectTabByIndex( index integer )
```

Set the current active tab by it's index.

#### PropertySheet:CloseTabByIndex

```lua
PropertySheet:CloseTabByIndex( index number )
```

Close a tab by it's index.


#### PropertySheet:CloseTabByPanel

```lua
PropertySheet:CloseTabByPanel( panel Panel )
```

Close a tab by it's panel.