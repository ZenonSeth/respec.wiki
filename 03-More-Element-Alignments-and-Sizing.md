## Element Size
All physical elements have a width and height, both of which can be set to an exact value, or be set to 0 in which case the size is determined by alignment.

Note: some elements also support auto-sizing, by calculating the size of the text in them -  but that's the same as setting a fixed width, only it's auto-calculated. This is covered [elsewhere](https://github.com/ZenonSeth/respec/wiki/05-Auto%E2%80%90sized-Elements).

## Multiple alignment

If we have a button with a fixed width and set both its start and end alignment, the button gets centered between its start and end point:
```lua
local elem = respec.elements
respec.Form({ ver = 5, w = 8, h = 4, paddings = 0.1,},
{
  elem.Button { id = "btn_center",
    w = 3.2, h = 1,
    text = "This button is centered\nin the parent layout",
    toStart = true, toEnd = true,
  },
})
```
We get:

![image](https://github.com/user-attachments/assets/26c0be04-c3d1-4637-820c-e1e4818f28b9)

This has a shorthand name, instead of writing `toStart = true, toEnd = true` you can write `centerHor = true`

The same behavior works when aligning to elements instead of parent, in which case we would use `alignStart = "other_id", alignEnd = "other_id2`

## Bias
Using the same code as above, we can also control the horizontal placement of the element using the `biasHor` field. This must be a value between 0 and 1. Here's a two buttons same as above, but with different biases:
```lua
  elem.Button { id = "btn_bias1",
    w = 3.2, h = 1,
    text = "Bias of 0.2",
    centerHor = true,
    biasHor = 0.2, -- moves the button to be positioned 2/10ths of the way
  },
  elem.Button { id = "btn_bias2",
    w = 3.2, h = 1,
    text = "Bias of 0.8",
    below = "btn_bias1", centerHor = true,
    biasHor = 0.8, -- moves the button to be positioned 8/10ths of the way
  },
```
We get:

![image](https://github.com/user-attachments/assets/a999c8ca-93c1-436f-86ea-8a00f43e2297)

For vertically aligned elements, use `biasVer` instead.

Of course you can still position other elements relative to these element's start/end values. 

But if you want to center multiple elements as a group, you need to create a [Chain](https://github.com/ZenonSeth/respec/wiki/04-Element-Chains).

## Size of 0

Setting an element's width or height to 0 lets that element's size be entirely determined by its corresponding alignment (start/end for width, or top/bottom for height. If you don't set both the corresponding alignments, then the element just won't have a width at all.

In this case, because we align to parent, if we change the first button's width to 0 with `w = 0`, the element instead fills the entire available space. 
Note that the 'biasHor' doesn't have any effect anymore.

```lua
  elem.Button { id = "btn_bias1",
    w = 0, h = 1, -- notice `w` is now 0
    text = "Bias of 0.2",
    centerHor = true,
    biasHor = 0.2, -- no longer has any effect, can now be deleted because width is set to 0
  },
  elem.Button { id = "btn_bias2",
    w = 3.2, h = 1,
    text = "Bias of 0.8",
    below = "btn_bias1", centerHor = true,
    biasHor = 0.8, -- moves the button to be positioned 8/10ths of the way
  },
```

We get:

![image](https://github.com/user-attachments/assets/e1de6dbd-f639-4218-8a01-b978a18bfa75)

## Example with aligning to other elements
This also works if elements are aligned to other element's bounds, not just to parent layout's bounds:

```lua
  elem.Button { id = "btn_bias1",
    w = 3.2, h = 1,
    text = "Bias of 0.2",
    centerHor = true,
    biasHor = 0.2, -- moves the button to be positioned 2/10ths of the way
  },
  elem.Button { id = "btn_bias2",
    w = 3.2, h = 1,
    text = "Bias of 0.8",
    below = "btn_bias1", centerHor = true,
    biasHor = 0.8, -- moves the button to be positioned 8/10ths of the way
  },
  respec.elements.Button { id = "btn_align_to_other",
    w = 0, h = 1,
    text = "Width 0 button, but aligned\nto other's start/end",
    alignStart = "btn_bias1", alignEnd = "btn_bias2",
  },
  respec.elements.Button { id = "btn_fixed_aligned",
    w = 4.2, h = 1,
    text = "Fixed width button, but aligned\nto other's start/end",
    below = "btn_align_to_other",
    alignStart = "btn_bias1", alignEnd = "btn_bias2",
  },
```
We get:

![image](https://github.com/user-attachments/assets/dbf1caa7-8889-4a8b-8a7f-b2bdcd76c3c2)

