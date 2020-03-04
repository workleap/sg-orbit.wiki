## @orbit-ui/semantic-ui-theme [patch]
- Fix selection dropdown input left padding to be aligned with the items content.
- Reset dropdown item image margin-right to `0.5rem`.

## @orbit-ui/react-dropdown [minor]
- Added a focus state to inline dropdown.
- Inline dropdown font size is relative to its parent.
- Added support for loading (standard dropdown only).
- Icon in a dropdown item are now vertically aligned.
- Clearable dropdowns X icon was too big, this is now a thing of the past.
- Added support for description in a dropdown item (https://react.semantic-ui.com/modules/dropdown/).
- Dropdown actions are now a possibility.
- Error state was broken, a border has been added to the whole dropdown.
- A dropdown item doesn't support the `image` prop anymore use `avatar` instead (not flag as breaking since it was not used). [#199](https://github.com/gsoft-inc/sg-orbit/issues/199)
- A dropdown item doesn't support the `icon` prop anymore, use `icons` instead (not flag as breaking since it was not used).
- A dropdown item doesn't support `content` prop anymore (not flag as breaking since it was not used).
- Dropdown now open on enter keypress [#237](https://github.com/gsoft-inc/sg-orbit/issues/237).

## @orbit-ui/react [patch]
- Added `form.css` to css bundle [#235](https://github.com/gsoft-inc/sg-orbit/issues/235)

## @orbit-ui/react-date-picker [minor]
- Non fluid date pickers container are now `inline-block` instead of `inline-flex`.
- Fluid date pickers container now have a `width` of 100%.

## @orbit-ui/react-search-input [minor]
- Non fluid search-inputs container are now `inline-block` instead of `inline-flex`.
- Fluid search-inputs container now have a `width` of 100%.