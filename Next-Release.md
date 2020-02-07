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

## @orbit-ui/react-button [patch]

- Added support for `ref`

## @orbit-ui/react-label [patch]

- Added support for `ref`
- Added `icon` and `iconPosition` props. Those properties are the preferred way to specify an icon as the content of a label.

## @orbit-ui/react-input [new]

- All `<Input />` should now use this package instead of "semantic-ui-react".
- All inputs should use the `transparent` prop instead of specifying `className="transparent"`

## @orbit-ui/icons [breaking]

- Removed the `<CancelIcon />`, use `<CloseIcon />` instead.