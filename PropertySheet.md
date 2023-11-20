This page shows the contents of the `PropertySheet` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

local sheet = WinGUI:Create( "PropertySheet", window )
sheet:Dock( WinGUI.DOCK.TOP )

sheet.OnSwitchTab = function( index, panel )
    print( "Current tab index:", index )
end

-- Create our first tab
local firstPanel = sheet:AddTab( "First Tab" )

-- then add a label to it's panel
local label = WinGUI:Create( "Label", firstPanel )
label.text = "I'm on the first tab!"
label:Dock( WinGUI.DOCK.TOP )

-- Create our second tab
local secondPanel = sheet:AddTab( "Second Tab" )

-- then add a button to it's panel
local button = WinGUI:Create( "Button", secondPanel )
button.text = "I'm on the second tab!"
button:Dock( WinGUI.DOCK.TOP )

-- Create our third tab
local thirdPanel = sheet:AddTab( "Third Tab" )

-- then add a button that closes it
local buttonCloseTab = WinGUI:Create( "Button", thirdPanel )
buttonCloseTab.text = "Close the third tab"
buttonCloseTab:Dock( WinGUI.DOCK.TOP )

buttonCloseTab.OnClick = function()
    -- you can use the tab panel itself to close a tab (recommended)
    sheet:CloseTabByPanel( thirdPanel )

    -- or close a tab by a specific index
    -- sheet:CloseTabByIndex( 3 )
end
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| PropertySheet._tabs | table[] | Array of tables, each containing the keys `label` and `w` for the tab width. Do not modify directly.
| PropertySheet._panels | Panel[] | Array of panels. Do not modify directly.
| PropertySheet._currentTab | integer | Index of the selected tab. Do not modify directly.

## Methods

#### PropertySheet.OnSwitchTab

```lua
PropertySheet.OnSwitchTab = function( index: integer, panel: Panel ) ... end
```

Called after switching tabs.

#### PropertySheet:Clear

```lua
PropertySheet:Clear()
```

Wipes everything, removes all tabs and their panels.

#### PropertySheet:AddTab

```lua
Panel = PropertySheet:AddTab( label: string )
```

Adds a new tab, and returns the panel associated with it.

Then, you can add child panels to said panel, or even remove a tab later with `PropertySheet:CloseTabByPanel( panel )`

#### PropertySheet:SelectTabByIndex

```lua
PropertySheet:SelectTabByIndex( index: integer )
```

Set the current active tab by it's index.

#### PropertySheet:CloseTabByIndex

```lua
PropertySheet:CloseTabByIndex( index: number )
```

Close a tab by it's index.


#### PropertySheet:CloseTabByPanel

```lua
PropertySheet:CloseTabByPanel( panel: Panel )
```

Close a tab by it's panel.