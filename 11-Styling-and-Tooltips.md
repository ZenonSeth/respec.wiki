## Tooltips

Every Physical Element (aka element that shows up on screen) in ReSpec supports a tooltip entry in their spec: 
```lua
  tooltip = "some tooltip"
```
This will generate a corresponding `tooltip[]` formspec string. For elements that have IDs, it will generate a tooltip for that ID. For elements that don't support an ID in formspec terms, it will instead create an area tooltip based on the element's position/size. For example:
```lua
respec.Form({ver = 5, paddings = 0.5 },
{
  elem.Label {
    text = "Hello Luanti World!",
    tooltip = "You're seing this because you're\novering over the area of the label"
  }
})
```
Results in:

![image](https://github.com/user-attachments/assets/2dc63eb5-d613-4b09-ac6f-15e6d8e2d9f7)

The color of all tooltips in a form can be changed by adding `tooltipFontColor` and `tooltipBgColor` in the formspec's definition:
```lua
respec.Form({
  ver = 5, paddings = 0.5,
  tooltipBgColor = "#448844",
  tooltipFontColor = "#FFFF55",
},
{
  elem.Label {
    text = "Hello Luanti World!",
    tooltip = "You're seing this because you're\novering over the area of the label"
  }
})
```
Results in:

![image](https://github.com/user-attachments/assets/519c3c04-dac8-4641-a8ab-979eb5995157)

## Styling


### Per element

Every physical element that has an ID supports a `style = {..}` style entry in its own specification.<br>
For full details and list of which elements, [see the API documentation](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#element-style-definition)

```lua
forms.FormCreation = respec.Form({ ver = 5, paddings = 0.5 },
{
  elem.Button {
    text = "A Stylish Button",
    style = {
      bgimg = "btn.png",
      bgimg_middle = 6,
      hovered = { bgimg = "btnhov.png" },
      pressed = { bgimg = "btnprs.png" },
    }
  },
})
```
Results in a button that has a nine-patch image for its 3 states (default, hovered, pressed):

![image](https://github.com/user-attachments/assets/bd45caa5-048c-45a9-83dc-d3246cf9da99) ![image](https://github.com/user-attachments/assets/a8b6e3eb-a466-4d31-8e21-94b7a793ece5) ![image](https://github.com/user-attachments/assets/d38be100-541b-4530-8dad-1a5cb0ddc6ed)

### Per element type

All elements also support styling via [StyleType](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#styletype) - which has a bit different styling structure than per-element styling, but the same basic properties.

As example if we want to apply the above button styling to all buttons, instead of just one button, we would do:
```lua
respec.Form({ ver = 5, paddings = 0.5 },
{
  elem.StyleType {
    target = "button",
    bgimg = "btn.png",
    bgimg_middle = "6",
  },
  elem.StyleType {
    target = "button:hovered",
    bgimg = "btnhov.png",
  },
  elem.StyleType {
    target = "button:pressed",
    bgimg = "btnprs.png",
  },
  elem.Button { id = "btn1",
    text = "Button 1",
  },
  elem.Button { id = "btn2",
    text = "Button 2",
  },
})
```
The `StyleType` applies the style to all buttons that appear after it:

![image](https://github.com/user-attachments/assets/df9e156d-d808-444e-b12f-220e172bb62e)

`StyleType` is also the only way to style formspec elements that do not support an ID.