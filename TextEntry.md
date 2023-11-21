This page shows the contents of the `TextEntry` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

local entry = WinGUI:Create( "TextEntry", window )
entry.placeholder = "Type something..."
entry.maxCharacters = 100
entry:Dock( WinGUI.DOCK.TOP )

entry.OnChange = function( value )
    print( "OnChange: ", value )
end

entry.OnEnter = function( value )
    -- say in chat
    concmd( "say " .. value )

    -- empty the text box
    entry.value = ""
end
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| TextEntry.value | string | The text content.
| TextEntry.font | string | The font name.
| TextEntry.textColor | Color | The text color.
| TextEntry.backgroundColor | Color | The background color.
| TextEntry.maxCharacters | string | The character limit.
| TextEntry.placeholder | string | Placeholder text, shown when empty.
| TextEntry._caret | integer? | The caret position, only set while editing. Do not modify directly.

## Methods

#### TextEntry.OnEnter

```lua
TextEntry.OnEnter = function( value: string ) ... end
```

Called when the user presses _enter_.

#### TextEntry.OnChange

```lua
TextEntry.OnChange = function( value: string ) ... end
```

Called when the user changes the content.

#### TextEntry:InsertAt

```lua
TextEntry:InsertAt( pos: integer, char: string )
```

Inserts a character in the desired position.