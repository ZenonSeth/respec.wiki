## Container

[Containers](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#container) act like a sub-layout in a form. They correspond to formspec `container[]` element.

Containers must have their width and height either defined via `w = #, h = #` or implicitly defined by aligning the corresponding top/bottom start/end.

Containers do not clip their content, unlike ScrollContainers.

Elements provided to their `elements = {...}` list can be aligned relative to each other with all the normal rules, but cannot align to elements outside the containers.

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
