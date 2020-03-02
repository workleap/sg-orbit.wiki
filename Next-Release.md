## @orbit-ui/semantic-ui-theme [minor]
- textarea is not resizable by default anymore.
- dropdown support large size.
- dropdown options respect the select height.
- when using a custom trigger the selected look was not applied, this is fixed now.

## @orbit-ui/react-input [minor]
- Added a `resizable` prop to the TextArea component.

## @orbit-ui/react-dropdown [new]
- All dropdown should use this component instead of semantic-ui-react dropdown component.

## @orbit-ui/react-icons [breaking]
- `<Icon />` and `<MultiVariantIcon />` now accept a component type instead of a React element.
- Added HOC factories `Icon.create` and `MultiVariantIcon .create`

## @orbit-ui/tachyons [patch]
- Fix Apricot fill styles [#208](https://github.com/gsoft-inc/sg-orbit/issues/208)

## @orbit-ui/react-components [patch]
- Added missing exports