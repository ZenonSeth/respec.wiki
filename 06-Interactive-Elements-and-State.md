## The Form's state

Forms have a concept of `state` - a lua table that persists from the `show(..)` function, until the form is closed.

While you can put any data you want in the state, there's two fields you shouldn't modify:
- `state.info` - which contains at the very least `playerName`, and can contain more (see [this page](https://github.com/ZenonSeth/respec/wiki/08-Forms-for-Nodes-and-Inventory-Utils))
- `state.rintern` - which may be used for storing internal data used by some elements to make life easier

The initial table can be given to a form's `show()` function, and the `state` is passed when creating the form, as well as to any event-handler functions in each element (e.g. button click listeners) where the `state` can be modified to change what is displayed on the form.

The form's state can be passed into the form's config function if its defined as a function and not a table, and the form's elements function - again if defined as function, and not just a table, e.g.:
```lua
respec.Form(
  function(initState) return { ver = 5 } end, -- this is the config function
  function(initState) return {} end -- this is the list of elements function
)
```

## Interactive Elements
Interactive elements are elements that the user can do something with and which send their data back to the server for your mod to process.

There's two types of interactive elements in Respec:
- Ones that have `onClick` functions:<br>
  These must follow the format of `onClick = function(state, fields)`<br>
  The following elements require a `onClick` function:
  - [Button](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#button)
  - [ImageButton](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#imagebutton)
  - [ItemButton](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#itembutton)
  - [ButtonUrl](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#buttonurl)
  - [Checkbox](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#checkbox)
- Ones that have `listener` functions<br>
  These must follow the format of `listener = function(state, value, fields)`<br>
  The following elements require a `listener` function:
  - [Dropdown](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#dropdown)
  - [Field and PasswordField](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#field-and-passwordfield)
  - [TextList](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#textlist)
  - [Scrollbar](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#scrollbar)
  - [ScrollContainer](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#scrollcontainer), as `scrollbarListener` when using its built-in scrollbar
  - [Image](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#image), when using an animation
  - [Hypertext](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#hypertext)

In both cases, the field (either `onClick` or `listener`) must be defined as part of the Element's definition.

In both cases, the parameters are:
- `state` is the form's state - which can be modified - this is the same object that gets sent to a form's config and elements function
- `value` is only for the `listener` format, and usually contains the value of the event, which may be exploded - see the [API doc for each element](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#list-of-physical-elements).
- `fields` is the rest of the `fields`, in the same format as sent by Luanti's `register_on_player_receive_fields` API

## Example
The following code is a self-contained definition of a form:
```lua
local elem = respec.elements

local colors = {"white", "red", "green", "blue", "yellow", "black"}
local myForm = respec.Form(
  function(init)
  local colorIndex = init.clr_index or 1
  return {
    ver = 5, w = 9, h = 3,
    paddings = 0.2,
    pixelBorder = colors[colorIndex],
    defaultElementMargins = { hor = 0.1, ver = 0.1 }
  }
  end,
  function(init)
    return {
      elem.Label { id = "ltitle",
        centerHor = true,
        text = "Welcome "..init.info.playerName.."!"
      },
      elem.Label { id = "lcount", h = 0.5,
        below = "ltitle",
        text = "Pressed button: "..(init.counter or 0).." times"
      },
      elem.Button { id = "btncount",
        after = "lcount", alignTop = "lcount",
        text = "Click to increment counter",
        onClick = function(state, fields)
          state.counter = (state.counter or 0) + 1
        end
      },
      elem.Label { id = "lcolor",
        h = 0.5,
        below = "lcount",
        text = "Pick border color:"
      },
      elem.Dropdown { id = "dropcolor",
        w = 3, after = "lcolor", centerVer = "lcolor",
        index = init.clr_index or 1,
        items = colors,
        indexEvent = true, -- send index as `value`, not the text of the item
        listener = function(state, value, fields)
          state.clr_index = tonumber(value) -- because value is still sent as a string
        end
      },
    }
  end
)
```
Which results in an interactive form that can set its own border color, and maintains a counter of how many times the button was clicked (until the form is closed):

![image](https://github.com/user-attachments/assets/0ca5414a-97cd-4bae-8fd5-dce7d97df26e)
