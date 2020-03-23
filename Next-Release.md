## @orbit-ui/semantic-ui-theme [patch]
- Fix selection dropdown input left padding to be aligned with the items content.
- Reset dropdown item image margin-right to `0.5rem`.

## @orbit-ui/react-dropdown [minor]
- Added support for description in a dropdown item (https://react.semantic-ui.com/modules/dropdown/).
- Dropdown now open on enter keypress [#237](https://github.com/gsoft-inc/sg-orbit/issues/237).
- Added support for basic Dropdown menu. [#241](https://github.com/gsoft-inc/sg-orbit/issues/241)

## @orbit-ui/react-select [new]
- Use `<Select />` instead of `<Dropdown selection />` and `<Dropdown inline />`.
- Select actions are now a possibility.
- Select error state was broken, a border has been added to the whole box.
- A select item doesn't support the `image` prop anymore use `avatar` instead (not flag as breaking since it was not used). [#199](https://github.com/gsoft-inc/sg-orbit/issues/199)
- A select item doesn't support the `icon` prop anymore, use `icons` instead (not flag as breaking since it was not used).
- A select item doesn't support `content` prop anymore (not flag as breaking since it was not used).
- Added a focus state to inline select.
- Inline select font size is relative to its parent.
- Added support for loading (standard select only).
- Icon in a select item are now vertically aligned.
- Clearable select X icon was too big, this is now a thing of the past.
- Added support for multiple values select

## @orbit-ui/react [patch]
- Added `form.css` to css bundle [#235](https://github.com/gsoft-inc/sg-orbit/issues/235)

## @orbit-ui/react-date-picker [minor]
- Non fluid date pickers container are now `inline-block` instead of `inline-flex`.
- Fluid date pickers container now have a `width` of 100%.
- `<DateRangePicker` and `SingleDatePicker` now render a readonly "@orbit-ui/react-input" component instead of rendering is own custom readonly input. [#175](https://github.com/gsoft-inc/sg-orbit/issues/175)
- Added support for `style` prop.

## @orbit-ui/react-search-input [minor]
- Non fluid search-inputs container are now `inline-block` instead of `inline-flex`.
- Fluid search-inputs container now have a `width` of 100%.
- Input clear button is using the new `button` prop instead of rendering a custom clear button.
- Added support for `style` prop.

## @orbit-ui/react-popup [minor]
- Added `<Tooltip />` HOC. Use this component instead of `<Popup />` from "semantic-ui-react".

## @orbit-ui/react-input [minor]
- Added a `button` prop. [#175](https://github.com/gsoft-inc/sg-orbit/issues/175)

## @orbit-ui/react-button [patch]
- Button in loading now hide label or tag [#262](https://github.com/gsoft-inc/sg-orbit/issues/262)

## @orbit-ui/react-multi-select [minor]
- Added support for `style` prop.

## @orbit-ui/react-popup [minor]
- Added support for `style` prop.