## @orbit-ui/semantic-ui-theme [breaking]

- Nested `<Icon />` are not supported anymore, use a SVG icon.
- To render a tag you must now specify the [tag](https://react.semantic-ui.com/elements/label/#types-tag) modifier of a `<Label />` component (e.g. `<Label tag></Label/>`).
- Fluid button will not be `display: block` anymore. It will keep the default button display e.g. `display: flex`.
- Button are now `justify-content: center` by default.
- Fixed a bug where medium labels with icons were not 40px.
- Labels now support multiple sizes [#96](https://github.com/gsoft-inc/sg-orbit/issues/96)
- Tiny labels is now `24px` in height, mini is the `16px`. [#96](https://github.com/gsoft-inc/sg-orbit/issues/96)
- Mini labels in button lost their default right margin, in order to regain it the tag property must be set.
- Empty labels sizes have changed mini is `6px`, tiny is `8px`.
- Basic labels border size is now `1px`.
- Basic labels borders are not set using box-shadow [#127](https://github.com/gsoft-inc/sg-orbit/issues/127)

## @orbit-ui/react-date-picker [breaking]

- Added a `size` prop with "tiny", "small", "medium" and "large" values. [#92](https://github.com/gsoft-inc/sg-orbit/issues/92)
- The default height of a date-picker have changed from 48px to 40px. This means that all current DateRangePicker and SingleDatePicker (InlineSingleDatePicker is fine) which requires to keep an height of 48px should set the `size` prop to "large".

## @orbit-ui/react-button [new]

- All `<Button />` should now use this package instead of "semantic-ui-react".
- Added support for `naked` button. [#93](https://github.com/gsoft-inc/sg-orbit/issues/93) [#107](https://github.com/gsoft-inc/sg-orbit/issues/107)
- Added `ghost` prop instead of specifying manually a CSS class.
- Added `label` prop to format a button to accept a nested label. [#111](https://github.com/gsoft-inc/sg-orbit/issues/111)

## @orbit-ui/react-label [new]

- All `<Label/>` should now use this package instead of "semantic-ui-react".
- Added support for `naked` label. [#127](https://github.com/gsoft-inc/sg-orbit/issues/127)

## @orbit-ui/foundation [patch]

- Fix code linting

## @orbit-ui/react-components-shared [minor]

- Added a few utilities to flag Semantic UI React props that are not supported by Orbit