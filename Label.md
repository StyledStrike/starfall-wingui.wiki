This page shows the contents of the `Label` class.

This panel inherits fields and functions from the `Panel` class.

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
Label:SetContentAlignment( alignment WinGUI.CONTENT_ALIGN, padding number? )
```

Set the alignment of the label's contents, with a optional padding. See [content align modes here](https://github.com/StyledStrike/starfall-wingui/wiki/WinGUI#winguicontent_align).
