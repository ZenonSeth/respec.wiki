## Table

Respec's [Table](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#table) element corresponds to the `table` formspec element, and incorporates the`tablecolumns` and `tableoptions` into its definition. The API doc linked contains the full specification - many of the values correspond directly to the `tableoptiosn` or `tablecolumns` definitions from Luanti's formspec documentation.

Here is an example to help:

```lua
respec.Form(
  { ver = 5, defaultElementMargins = 0.1 },
  function (init)
    return {
      elem.Label { id = "linf",
        text = "Selected cell: "..(init.cell or "")
      },
      elem.Table {
        w = 12, h = 2, below = "linf",
        index = init.selRow,
        config = {
          color = "#FFFFA0",
          bg = "#23232222",
          border = false,
          highlight = "#337733",
          opendepth = 1,
        },
        columns = { -- Specifies the format of the columns, left to right
          "tree",
          "text,align=left,tooltip=Task name",
          "image,align=right,0=blank.png,1=check_off.png,2=check_on.png",
          "color",
          "text,align=left,tooltip=Task description",
        },
        cells = {
          -- this defines the data. The ordering is row by row, left to right
          -- This data must following the format specified by `columns` above
          0, "Main tasks",      0, "#333333", "",
          1, "Read tutorial",   1, "#FFFF33", "Go to spawn and read the tutorial",
          1, "Agree to rules",  1, "#66FF33", "Read the rules book and agree",
          1, "Find the badger", 2, "#AAAAFF", "Follow the trail...",
        },
        listener = function(state, value, fields)
          state.selRow = value.row
          state.cell = tostring(value.type).." = "..tostring(value.column)..":"..tostring(value.row)
        end
      }
    }
  end)
```
Results in:

![image](https://github.com/user-attachments/assets/b0982be6-29d4-4fe7-aa20-091e93356ab9)




