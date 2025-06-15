## Container

[Containers](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#container) act like a sub-layout in a form. They correspond to formspec `container[]` element.

Containers must have their width and height either defined via `w = #, h = #` or implicitly defined by aligning the corresponding top/bottom start/end.

Containers do not clip their content, unlike ScrollContainers.

Elements provided to their `elements = {...}` list can be aligned relative to each other with all the normal rules, but cannot align to elements outside the containers.
```lua
respec.Form(
  { ver = 6 },
  {
    elem.Label { id = "ltitle",
      text = "Some other\ncontent here"
    },
    elem.Container { id = "con1",
      below = "ltitle", w = 6, h = 4,
      toStart = true,
      pixelBorder = "#cc2", -- added to make container location visible
      elements = {
        elem.Image { id = "i1",
          image = "img01.jpg", ratio = 1.5,
          h = 1, toTop = true, toStart = true, toEnd = true,
        },
        elem.Label { id = "1lbl",
          text = "This is a static container.\nAll elements are offset by its position\nthough not clipped to its bounds.",
          below = "i1", center_hor = true,
        },
        elem.Image { id = "i2", 
          image = "img02.jpg", ratio = 1.5,
          h = 1.5, below = "1lbl",  alignStart = "i1", alignEnd = "i1",
        }
      },
    },
  }
)
```
Results in:

![image](https://github.com/user-attachments/assets/28a8f369-fc06-4bc8-b77a-26daffdea3c7)


## ScrollContainer

[Scroll Containers](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#scrollcontainer) also act like a sub-layout in a form. They correspond to formspec `scroll_container[]` element.

ScrollContainers must have their width and height either defined via `w = #, h = #` or implicitly defined by aligning the corresponding top/bottom start/end.

ReSpec Scroll Containers also don't require a scrollbar to be set - they will automatically add one to the right (if vertical) or bottom (if horizontal).<br>
This bar will be automatically sized and its parameters determined by the content of the scroll container - this works on all formspec versions that support `scroll_container` (version 3 and above). It is possible (See API doc) to set your own, if you really want to.

They have an `orientation` which defaults to `vertical`: 
- Elements in `vertical` Scroll Containers cannot use `toBottom` to align to parent's bottom
- Elements in `horizontal` Scroll Containers cannot use `toEnd` to align to parent's end

ScrollContainers also provide, by default, their own scorllbar that gets sized to their content. This can be overriden. 

ScrollContainers also clip their content, unlike Containers.

Elements provided to their `elements = {...}` list can be aligned relative to each other with all the normal rules, but cannot align to elements outside the containers.

```lua
respec.Form(
  { ver = 6 },
  {
    elem.Label { id = "ltitle",
      text = "Some other\ncontent here"
    },
    elem.ScrollContainer { id = "con2", -- defaults to vertical orientataion when not specified
      below = "ltitle",
      -- marginTop = 6, marginStart = 2,
      w = 5, h = 2.02,
      alignStart = "con1", pixelBorder = "#2c2",
      elements = {
        elem.Image { id = "2i1",
          image = "img01.jpg", ratio = 1.5,
          h = 1, toTop = true, toStart = true, toEnd = true,
        },
        elem.Label { id = "2lbl",
          text = "This is a vertically scrolling container\nAll elements are offset by its position\nAND are also clipped to its bounds",
          below = "2i1", center_hor = true,
        },
        elem.Image { id = "2i2",
          image = "img02.jpg", ratio = 1.5,
          h = 1.5, below = "2lbl", centerHor = "2i1",
        }
      },
    },
  }
)
```


Results in:

![image](https://github.com/user-attachments/assets/f3658163-0f5b-4456-85ef-912f7196be96)

