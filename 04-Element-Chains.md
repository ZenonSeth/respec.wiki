## What are chains?
Chains are a way of grouping elements together and positioning them together along a horizontal or vertical direction.

As with all alignments, an element can be in a horizontal chain with some elements, but aligned vertically with other elements.

Note that chains also respect element's margins, if any, for positioning/spacing - however no margins are set in the below examples.

## Simplest chain
To create a chain, you need 2 or more elements such that:
- One element, considered the 'first' of the chain, explicitly has its `start` aligned to a fixed position, such as the end of another element that's not in the chain, or parent's start.
- One element, considered the 'last' of the chain explicitly has its `end` aligned to a fixed position, such as the end of another element that's not in the chain, or parent's end.
- All other elements in between align their starts/ends to each other or to the 'first' or 'last' element of the chain

For example:
```lua
local elem = respec.elements
respec.Form({ ver = 5, w = 10, h = 4 },
{
  elem.Button { id = "ch1_b1",
    text = "One", w = 2,
    toStart = true, before = "ch1_b2",
  },
  elem.Button { id = "ch1_b2",
    text = "Two", w = 2,
    after = "ch1_b1", before = "ch1_b3",
  },
  elem.Button { id = "ch1_b3",
    text = "Three", w = 2,
    after = "ch1_b2", toEnd = true,
  },
})
```
Results in:

![image](https://github.com/user-attachments/assets/e8ccc700-de05-4738-a808-a367bb66129c)

## Chain types:
There are 3 different chain types:
- Packed: the default, if no chain type is specified - seen above<br>
  This is the default if not set, but can be set by adding `chainTypeHor = respec.const.chain_packed` on the 1st element of the chain
- Spread: a chain type where elements are spread apart equal distance from each other and their start/end<br>
  Can be set by adding `chainTypeHor = respec.const.chain_spread` on the 1st element of the chain
- Spread Inside: a chain type where the first and last element are stuck to the side, but others are spread apart equally between them<br>
  Can be set by adding `chainTypeHor = respec.const.chain_spread_inside` on the 1st element of the chain

Chain types are specified by adding either `chainTypeHor` or `chainTypeVer` to the **first** element in the chain. There's no need to specify the chain type in the other elements in the chain, and adding it there makes no difference.

To illustrate that visually, taking the same buttons, but:
- Buttons `A1`, `A2`, `A3` have `chainTypeHor = respec.const.chain_packed` specified in button `A1` (`chain_packed` would be used anyway if none was specified)
- Buttons `B1`, `B2`, `B3` have `chainTypeHor = respec.const.chain_spread` specified in button `B1`
- Buttons `C1`, `C2`, `C3` have `chainTypeHor = respec.const.chain_spread_inside` specified in button `C1`

![image](https://github.com/user-attachments/assets/3d2b55ff-bf08-4d64-9e28-b6618c90d08f)

## Bias
Chains like the above, also make use of the bias - where horizontal chains use `biasHor` and vertical chains use `biasVer`. Like with chain type, this bias needs to only be specified in the 1st element of the chain, and must be a value between 0 and 1, where 0 will make the chain flush to its starting alignment and 1 will put it flush with its ending alignment.

For example, taking the first screenshot above, where default chain type (packed) is used, but adding `biasHor = 0.8` on the 1st Button, we get:

![image](https://github.com/user-attachments/assets/82f521b5-8c68-499f-964d-07c6c190e7f6)

## Weighted Chains

There's another use for chains. If one or more elements in the chain have a corresponding size of 0 (in the above examples, a width of 0), then that element will spread out to fill out all available space, pushing the other elements to the side (but letting them keep their fixed widths). In this case, the `chainTypeHor/chainTypeVer` doesn't matter and makes no difference to element positioning.

For example:
```lua
  elem.Button { id = "ch4_b1",
    text = "D1", w = 2,
    toStart = true, before = "ch4_b2",
    chainTypeHor = respec.const.chain_spread_inside -- this can be removed, as it won't matter when an element has w = 0
  },
  elem.Button { id = "ch4_b2",
    text = "D2", w = 0, -- note that this button has w = 0
    after = "ch4_b1", before = "ch4_b3",
  },
  elem.Button { id = "ch4_b3",
    text = "D3", w = 2,
    after = "ch4_b2", before = "ch4_b4",
  },
  elem.Button { id = "ch4_b4",
    text = "D4", w = 2,
    after = "ch4_b3", toEnd = true,
  },
```
![image](https://github.com/user-attachments/assets/bdfdda66-a2f9-4aea-88d3-4fbe3a732a54)

Notice how D2 has spread to fill out the remaining space after D1, D3, and D4 take up their fixed space.

It's possible to also have multiple elements in the chain have a size of 0, in which case they will split the remaining space.
For example, setting `w = 0` on D3 in the example above, we now get:

![image](https://github.com/user-attachments/assets/9abc4c70-a108-49e0-a391-e94109c886bc)

Further, let's say we want D3 to take up twice the space that D2 has taken. We can do that by adding `weightHor= 2` (use `weightVer` if vertical chain). 

By default, if not specified, each element in the chain is assumed to have a weight of 1, so by setting `weightHor = 2` on D3, we make it take up twice as much space. We now get:

![image](https://github.com/user-attachments/assets/eb336c5c-998a-49e1-bbe8-31ce983e15bb)

You can also make every element in a chain have a size of 0 (in the above case, `w = 0`) - and they will spread out equally:

Without weights:

![image](https://github.com/user-attachments/assets/2f3d1329-72f3-4ec2-938c-66485b861826)

With D3 having `weightHor = 2`:

![image](https://github.com/user-attachments/assets/514cccd9-d6c9-444e-a149-765bad288e25)

