This page shows the contents of the `Label` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

-- Default label
local defaultLabel = WinGUI:Create( "Label", window )
defaultLabel.text = "Hello world!"
defaultLabel:Dock( WinGUI.DOCK.TOP )

-- Label with custom font, colors and content alignment
local customLabel = WinGUI:Create( "Label", window )
customLabel.h = 50
customLabel.text = "Hello world!"
customLabel.font = "Trebuchet24"
customLabel.textColor = Color( 255, 255, 255 )
customLabel.backgroundColor = Color( 30, 30, 30 )
customLabel:SetContentAlignment( WinGUI.CONTENT_ALIGN.CENTER )
customLabel:Dock( WinGUI.DOCK.TOP )
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| Label.text | string | The label contents.
| Label.font | string | The label font name.
| Label.textColor | Color | Text color.
| Label.backgroundColor | Color or nil | Optional background color.

## Methods

#### Label:SetContentAlignment

```lua
Label:SetContentAlignment( alignment: WinGUI.CONTENT_ALIGN, padding: number? )
```

Set the alignment of the label's contents, with a optional padding. See [content align modes here](https://github.com/StyledStrike/starfall-wingui/wiki/WinGUI#winguicontent_align).