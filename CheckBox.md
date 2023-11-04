This page shows the contents of the `CheckBox` class.

This panel inherits fields and functions from the `Label` class.

## Fields

| Name | Type | Description |
|------|------|-------------|
| CheckBox.value | boolean | Is it checked?

## Methods

#### CheckBox.OnChange

```lua
CheckBox.OnChange = function( isChecked boolean ) ... end
```

**This can be overwritten safely.**

Optional function, called when the checkbox is check/unchecked by the user.