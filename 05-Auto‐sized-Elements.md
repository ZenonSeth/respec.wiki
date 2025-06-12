
## Elements that support Auto-sizing

For most elements, not providing an explicit size means their size is assumed to be 0 (size being either width or height in this case)

But for some elements, not providing a size means they will try to auto-size themselves to their content. This is also equivalent to setting their size to `respec.const.wrap_content` - which you can do if you want.

The following elements support autosizing:
- Label
- Checkbox
- Button
- ButtonUrl

It is possible to specify one size - say width - explicitly, but leave the other size - say height - as auto-measured (by not defining it, or by setting it to `respec.const.wrap_content`).

They base their size upon the text inside them - and while they try to account for form defined styles of font and font-size, it's not possible at the moment to account for user setting's font - so if the user goes to their setting and increases default font size, the elements won't adjust their width/height.

## Button Paddings

For `Button` and `ButtonUrl` elements, when the size is set to auto, there's another set of parameters that can be defined - padding:
```lua
  paddings = 3, -- set paddings on all four sides of the element to 3
  paddingsHor = 2, paddingsVer = 5, -- sets horizontal paddings to 2, and vertical paddings to 5
```
By default, if none are specified, all paddings are set to 0.1 on each side.

This defines the spacing around the inside of the button (as opposed to element margins, which every element has, which define the space outside the element).

For example, here is a simple Form wrapped around 3 different buttons:<br>
- Button A has no paddings set (which defaults to 0.1 on each side)
- Button B has `paddings = 0.5`
- Button C has `paddingsHor = 0.5, paddingsVer = 0.2`:

![image](https://github.com/user-attachments/assets/8805f8ea-ec4d-458b-9caf-b6beef24db0e)<br>
![image](https://github.com/user-attachments/assets/33a84826-081b-425a-b905-e34cd8997703)<br>
![image](https://github.com/user-attachments/assets/038de57e-4525-491c-b553-b6b18c04cd9a)<br>




