Respec provides some utility methods to make things easier.


## Inventory Utils

When specifying a [List](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#list) or a [ListRing](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#listring) you can use the [Inventory Util](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#inventory-utils) methods to make it easier:
```lua
respec.inv.player(playerName, listName)

respec.inv.player(listName)

respec.inv.node(pos, listName)

respec.inv.node(listName) -- this is tied in to the show_on_node_rightclick() function below

respec.inv.detached(invName, listName)
```
For full details, see the link above.

## Showing a form from a Node's rightclick

See [API doc for full info](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#showing-a-form-from-a-nodes-on_rightclick).

In short, if you have a form `myForm` and you want to show it from a node's `on_rightclick` callback, you can use this:
```lua
  local myForm = respec.Form(...) -- create a new form
  core.register_node("mymod:mynode", {
    -- other defs here
    on_rightclick = myForm:show_on_node_rightclick(nil, true)
     -- form will be shown when user right-clicks this node, but only if the user has protection access
  })
```

This is necessary for the method `respec.inv.node(listName)` to work correctly, as it stores the node's position in the info table.

You also have access to that info, and more - when using `show_on_node_rightclick` the `state` you get in your Form's config and elems functions (when they're specified as functions) will have this info:
```lua
  {
    info = {
      playerName = "player name", -- This is always present
      pos = position,
      node = nodeTable,
      nodeMeta = meta,
      player = objectRef,
      itemstack = ItemStack,
      pointed_thing = pointed_thing,
    }
  }
```
Again for full details see [the api doc](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#showing-a-form-from-a-nodes-on_rightclick).

## Example

This is a minimal example of a node that has 2 inventories and shows the player's main inventory too:
```lua
local elem = respec.elements
local my_chest_form = respec.Form(
  {
    ver = 5,
    paddings = 0.2,
  },
  function(state) return {
    elem.List { id = "list_in",
      w = 4, h = 2, -- these are in slot sizes, not coordinates
      inv = respec.inv.node("in"),
      margins = 0.25,
    },
    elem.List { id = "list_out",
      w = 2, h = 2, -- these are in slot sizes, not coordinates
      inv = respec.inv.node("out"),
      after = "list_in", margins = 0.25,
    },
    elem.List { id = "list_main",
      w = 8, h = 4, -- these are in slot sizes, not coordinates
      inv = respec.inv.player("main"),
      below = "list_in", margins = 0.25,
    },
    elem.ListRing {
      respec.inv.player("main"), -- things from main, go into `in` (next entry)
      respec.inv.node("in"), -- things from `in` go into `main` (next entry)
      respec.inv.player("main"),
      respec.inv.node("out"), -- things from `out` go into `main` (next entry - which is the 1st entry)
    },
  } end)

core.register_node("respec_book:my_chest", {
  description = "My Chest",
  drawtype = "normal",
  tiles = {"my_chest.png"},
  groups = { oddly_breakable_by_hand = 3 },
  after_place_node = function(pos, placer, itemstack, pointed_thing)
    local i = core.get_meta(pos):get_inventory()
    i:set_size("in", 8)
    i:set_size("out", 4)
  end,
  on_rightclick = my_chest_form:show_on_node_rightclick()
})
```

Result when right-clicked:

![image](https://github.com/user-attachments/assets/267467d6-4610-41ab-919c-c67b4ccb121a)

