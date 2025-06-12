# Respec

Respec is a [Luanti](https://www.luanti.org) library for easy creating of Formspecs.

Respec uses relative positioning to specify the layout of elements, which is what this Wiki describes with examples and visuals.

For a fully detailed reference of functions, see the [Respec API](https://github.com/ZenonSeth/respec/blob/main/doc/api.md)

## Element Arrangement

In Respec, the order in which you specify Elements does not matter for arrangement purposes.

Elements are arranged on screen relative to one another, and/or relative to layout bounds. This does not depend on which element is specified first in the list of elements.

The element order only matters for elements like `StyleType` which generally apply their styling only to elements that appear after their definition.

## Getting Started

See the [Creating a Form](https://github.com/ZenonSeth/respec/wiki/01.-Creating-a-Form) tab page on the right.

