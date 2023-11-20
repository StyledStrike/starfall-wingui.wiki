This page shows the contents of the `HSlider` class.

This panel inherits fields and functions from the [`Panel`](https://github.com/StyledStrike/starfall-wingui/wiki/Panel) class.

## Example

Create a window and add a few horizontal sliders with different values.

```lua
local window = WinGUI:Create( "Window" )
window.w = 300
window.h = 200
window:Center()
window:MakePopup()

-- First, a basic slider that accepts values from -100 to 100
local labelBasic = WinGUI:Create( "Label", window )
labelBasic.text = "Move the slider!"
labelBasic:Dock( WinGUI.DOCK.TOP )

local sliderBasic = WinGUI:Create( "HSlider", window )
sliderBasic.value = 0
sliderBasic.minValue = -100
sliderBasic.maxValue = 100
sliderBasic:Dock( WinGUI.DOCK.TOP )

sliderBasic.OnChange = function( value )
    labelBasic.text = "Value: " .. value
end

-- Second, a example of how you can make it only work with whole numbers
local labelRound = WinGUI:Create( "Label", window )
labelRound.text = "Move the slider!"
labelRound:Dock( WinGUI.DOCK.TOP )

local sliderRound = WinGUI:Create( "HSlider", window )
sliderRound.value = 0
sliderRound.minValue = 0
sliderRound.maxValue = 10
sliderRound:Dock( WinGUI.DOCK.TOP )

sliderRound.OnChange = function( value )
    -- Here, we simply round the value and put it right back into the slider.
    -- You can do whatever other processing you want here.
    value = math.round( value )

    sliderRound.value = value
    labelRound.text = "Value: " .. value
end
```

## Fields

| Name | Type | Description |
|------|------|-------------|
| HSlider.value | number | Slider value.
| HSlider.minValue | number | The min. value.
| HSlider.maxValue | number | The max. value.

## Methods

#### HSlider.OnChange

```lua
HSlider.OnChange = function( value: number ) ... end
```

**This can be overwritten safely.**

Optional function, called when the slider's value is changed by the user.