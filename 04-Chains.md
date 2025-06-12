## What are chains?
Chains are a way of grouping elements together and positioning them, along horizontal or vertical direction together.

As with all alignments, an element can be in a horizontal chain with some elements, but aligned vertically with other elements.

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
- Packed: the default, if no chain type is specified - seen above
- Spread: a chain type where elements are spread apart equal distance from each other and their start/end
- Spread Inside: a chain type where the first and last element are stuck to the side, but others are spread apart equally between them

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

