This page shows the contents of the `HSlider` class.

This panel inherits fields and functions from the `Panel` class.

## Fields

| Name | Type | Description |
|------|------|-------------|
| HSlider.value | number | Slider value.
| HSlider.minValue | number | The min. value.
| HSlider.maxValue | number | The max. value.

## Methods

#### HSlider.OnChange

```lua
HSlider.OnChange = function( value number ) ... end
```

Optional function, called when the the slider's value is changed by the user.