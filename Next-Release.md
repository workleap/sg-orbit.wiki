## @orbit-ui/semantic-ui-theme [breaking]

- Circular buttons sizes are now supported without icons [#102](https://github.com/gsoft-inc/sg-orbit/issues/102).
- `short` and `tall` buttons are not supported anymore, use `small`, `tiny`, `medium` and `large`  [#68](https://github.com/gsoft-inc/sg-orbit/issues/68).
- Group button supports `small`, `tiny`, `medium` and `large` sizes.
- Basic buttons border width is now 1px.
- Compact property is now widely supported.
- Ghost button support for icons. [#103](https://github.com/gsoft-inc/sg-orbit/issues/103)
- Basic button support for icons.
- The default height of an Input is now 40px. To have a height of 48px, you must specify `size="large"`. [#121](https://github.com/gsoft-inc/sg-orbit/issues/121)
- Added a "secondary" variant to the "ghost" button [#142](https://github.com/gsoft-inc/sg-orbit/issues/142)
- Medium input, button and label font-size is now 16px instead of 18px [#147](https://github.com/gsoft-inc/sg-orbit/issues/147)
- Button icons are now 4px from the text instead of .35em.
- Label icons are now 4px from the text instead of .35em.
- Inverted buttons are not supported anymore until further notice.
- Large button border radius is now half the button height.

## @orbit-ui/react-search-input [breaking]

- A search input is not fluid by default anymore. The `fluid` prop can be specified to have a fluid search input. [#135](https://github.com/gsoft-inc/sg-orbit/issues/135)
- A `size` prop have been added.
- The default height is now 40px. To have a height of 48px, you must specify `size="large"` [#122](https://github.com/gsoft-inc/sg-orbit/issues/122)
- Inner components are now imported from "@orbit-ui" instead of "semantic-ui-react".
- `icon` and `clearIcon` are now configurable
- Clear button is now `ghost`, `secondary` with a `<CloseIcon24 />` instead of a `<CancelIcon />`.

## @orbit-ui/react-date-picker [breaking]

- DateRangePicker & SingleDatePicker are not fluid by default anymore. To have a fluid date picker you must specify the `fluid` property.
- Inner components are now imported from "@orbit-ui" instead of "semantic-ui-react".
- Right padding is now 8px for `tiny` and `small` size
- Removed all `disabledIcon` props (not marking as breaking since it was not used)
- Clear button is now `ghost`, `secondary` with a `<CloseIcon24 />` instead of a `<CancelIcon />`.

## @orbit-ui/react-multi-select [breaking]

- Inner components are now imported from "@orbit-ui" instead of "semantic-ui-react".
- Added support for `size`.
- The default height is now 40px. To have a height of 48px, you must specify `size="large"` [#130](https://github.com/gsoft-inc/sg-orbit/issues/130)
- Selected items remove button is now `ghost`, `secondary` with a `<CloseIcon24 />` instead of a `<CancelIcon />`.

## @orbit-ui/react-button [breaking]

- The `icon` prop now accept an element or shorthand props instead of a bool. Icon should not be defined in button content anymore. [#115](https://github.com/gsoft-inc/sg-orbit/issues/115)
- Added the `iconPosition` prop defaulted to "left". [#115](https://github.com/gsoft-inc/sg-orbit/issues/115)
- The `label` prop now accept an element or shorthand props instead of a bool. [#156](https://github.com/gsoft-inc/sg-orbit/issues/156)
- The `tag` prop now accept an element or shorthand props instead of a bool. [#156](https://github.com/gsoft-inc/sg-orbit/issues/156)
- The `color` prop is not supported anymore, use a `background-color` instead. [#98](https://github.com/gsoft-inc/sg-orbit/issues/98)
- Added support for `ref`

## @orbit-ui/react-label [breaking]

- The `button` prop now accept an element or shorthand props instead of a bool. Button should not be defined in label content anymore. [#158](https://github.com/gsoft-inc/sg-orbit/issues/158)
- Added a `tag` prop accepting an element or shorthand props
- Added a `<Tag />` component. This component is basically an alias for `<Label circular empty />`. [#157](https://github.com/gsoft-inc/sg-orbit/issues/157)
- Added support for `ref`
- Added `icon` and `iconPosition` props. Those properties are the preferred way to specify an icon as the content of a label.

## @orbit-ui/react-input [new]

- All `<Input />` should now use this package instead of "semantic-ui-react".
- All inputs should use the `transparent` prop instead of specifying `className="transparent"`

## @orbit-ui/tachyons [patch]

- Normalized the hover and focus selectors of products. Which means that `bg-hover-*` is now `hover-bg-*`, `fill-hover-*` is now `hover-fill-*` [#151](https://github.com/gsoft-inc/sg-orbit/issues/151)

## @orbit-ui/icons [breaking]

- Removed the `<CancelIcon />`, use `<CloseIcon />` instead.
- Added a `createIconFromExisting` utility function (mostly used internally).

## @orbit-ui/foundation [breaking]

- Removed vendors colors `--outlook`(`#2873BA`), `--sharepoint`(`#2873BA`), `--teams`(`#575AA7`), `--planner`(`#33763A`), `--one-drive`(`#0045F5`).
- `--cloud-50` is now `#F4F6F8`.

## @orbit-ui/react-component-shared [minor]

- Added a `componentName` prop to `throwWhenUnsupportedPropIsProvided` and `UnsupportedSemanticPropError`.