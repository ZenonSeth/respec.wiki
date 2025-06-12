## Element properties
Every [physical element](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#physical-element) has 6 basic properties that determine its position and size:<br>
The 4 sides : **Top**, **Bottom**, **Start**, **End** and its **width** and **height**.

## Aligning to parent

By default, if no horizontal or vertical alignments are specified, elements assume toStart and toTop of parent:
```lua
respec.Form({
    ver = 5, w = 6, h = 4, paddings = 0.1,
  }, {
    elem.Button {
      text = "This button is aligned\ntoTop, toStart"
      -- with no horizontal or vertical alignment, the button assumes toStart and toTop to be the defaults
      -- this is the same as defining:
      -- toTop = true, toStart = true
    },
  })
```
Results in:

![image](https://github.com/user-attachments/assets/c11fb2d1-371e-4c99-8cae-59dd47511483)

And if we add specific alignments:
```lua
respec.Form({
    ver = 5, w = 6, h = 4, paddings = 0.1,
  }, {
    elem.Button {
      text = "This button is aligned\ntoBottom, toEnd",
      toBottom = true, -- aligns the bottom of this button to the bottom of the parent container
      toEnd = true, -- aligns the end of this button to the end of the parent container
    },
})
```
We get:

![image](https://github.com/user-attachments/assets/c3824415-1387-4c6f-a347-64c1c8515a20)


## Ordering elements


## Aligning to elements
