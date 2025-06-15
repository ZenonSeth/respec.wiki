The ReSpec `respec.elements.Tabs` element corresponds to the `tabheader` formspec element.

The [full spec can be found here](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#tabs)

## Tabs above form

The important thing to note is that by default, Tabs have the their `aboveForm` param set to to `true`, which means that, by default, tabs will appear above the form.<br>
In this state, tabs won't be affected by any alignments or form's padding - but you can still control their position in a limited way using their `margins`, if you wanted to.

```lua
respec.Form(
  { ver = 5, w = 8, paddings = 0.5 },
  function(init)
    return {
      elem.Tabs { id = "tabs",
        index = init.tabIdx or 1,
        items = { "Tab One", "Tab Two", "Tab Three", "Tab Four" },
        listener = function(state, value, fields)
          state.tabIdx = tonumber(value)
        end
      },
      elem.Label {
        text = "Selected tab index = "..(init.tabIdx or 1),
      }
    }
  end
)
```
Results in a form that show the tabs above it, and the selected index is displayed in a label:

![image](https://github.com/user-attachments/assets/fc7f8d3d-dd7d-411b-9530-c36f0c69a54c)

## Tabs in a form

If you want, you an also place, position, align and align-to tabs inside a form, by setting `aboveForm = false` on them.<br>
In this state, all alignments work as normal, though it is recommended that you set a width, otherwise the tabs default to taking up entire width of the layout.

You can also position other elements relative to them as normal.

```lua
respec.Form(
  {
    ver = 5, w = 8,
    paddings = 0.5,
  },
  function(init)
    return {
      elem.Tabs { id = "tabs",
        aboveForm = false, -- no longer auto-positioned above form
        w = 5, -- we also set width, not required, but recommended
        index = init.tabIdx or 1,
        items = { "Tab One", "Tab Two", "Tab Three", "Tab Four" },
        listener = function(state, value, fields)
          state.tabIdx = tonumber(value)
        end
      },
      elem.Label {
        text = "Selected tab index = "..(init.tabIdx or 1),
        below = "tabs",
      }
    }
  end
)
```
Results in:

![image](https://github.com/user-attachments/assets/b77e7ca2-f5d9-4a98-9bfe-aace1303905a)

As you can see, the tabs obey the set width, and add arrows to scroll left/right to see more, if they don't fit as demonstrated above.