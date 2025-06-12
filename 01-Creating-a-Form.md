A Form simply corresponds to a formpsec. When creating one, two parameters are required:
```lua
  respec.Form( configFunc, elemsFunc )
```
both `configFunc` and `elemsFunc` are allowed to be either a simple table, or a function that accepts a `state` and returns a table. States are described in another page.

The simplest form, with no elements, looks like this:
```lua
  respec.Form({ver = 5}, {})
```

The first parameter, the `configFunc` must always specify a formspec version, via `ver = #`, all other configurations are optional.

The above will just create an empty formspec with virtually 0 size.

We can add elements by simply using `respec.elements` functions, which you can localize for quicker usage. Example:

```lua
  local elem = respec.elements
  local myForm = respec.Form({ver = 5},
  {
    elem.Label { text = "Hello Luanti World!" }
  })
  myForm:show("singleplayer")
```
Results in:

![image](https://github.com/user-attachments/assets/b8037b35-8769-4d58-ae95-2fcfbe090a71)


Note that:
- We didn't specify a Form size: by default forms try to be just large enough to wrap around all its elements.
- We didn't specify a size for the Label: Labels are one of the few elements that support auto-sizing, by using text measurements.

Auto-sizing text isn't always ideal and has limitations and shortcomings, covered elsewhere.

In addition, most elements don't support any sort of auto-sizing, so usually a size is required.

## Form padding
The image above shows that the auto-sized form closely hugs the elements within it. We can add form padding to make more space:
```lua
forms.FormCreation = respec.Form({ver = 5, paddings = 0.5 },
{
  elem.Label { text = "Hello Luanti World!" }
})
```
Result:

![image](https://github.com/user-attachments/assets/3957647e-e43d-41b1-9a94-4e1dc1c32c78)

Paddings can be specified as a single value for all sides, or a table for horizontal/vertical, or per-side. See form API documentation for all the possible values.

## Formspec configuration
- [API reference to full properties of formspec's configFunc](https://github.com/ZenonSeth/respec/blob/main/doc/api.md#configfunction)