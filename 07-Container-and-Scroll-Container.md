## Container

[Containers](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#container) act like a sub-layout in a form. They correspond to formspec `container[]` element.

Containers must have their width and height either defined via `w = #, h = #` or implicitly defined by aligning the corresponding top/bottom start/end.

Containers do not clip their content, unlike ScrollContainers.

Elements provided to their `elements = {...}` list can be aligned relative to each other with all the normal rules, but cannot align to elements outside the containers.
```lua
respec.Form(
  { ver = 6 },
  {
    respec_book.style_buttons, -- this is just a StyleType element defined for ease of use
    -- respec_book.back_to_main_button, -- again just a common button with id `btnback`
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

They have an `orientation` which defaults to `vertical`: 
- Elements in `vertical` Scroll Containers cannot use `toBottom` to align to parent's bottom
- Elements in `horizontal` Scroll Containers cannot use `toEnd` to align to parent's end

ScrollContainers also provide, by default, their own scorllbar that gets sized to their content. This can be overriden. 

ScrollContainers also clip their content, unlike Containers.

Elements provided to their `elements = {...}` list can be aligned relative to each other with all the normal rules, but cannot align to elements outside the containers.

todo: examples
