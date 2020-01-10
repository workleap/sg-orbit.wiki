## @orbit-ui/semantic-ui-theme [breaking]

- Nested `<Icon />` are not supported anymore, use a SVG icon.
- To render a tag you must now specify the [tag](https://react.semantic-ui.com/elements/label/#types-tag) modifier of a `<Label />` component (e.g. `<Label tag></Label/>`).
- Fluid button will not be `display: block` anymore. It will keep the default button display e.g. `display: flex`.
- Button are now `justify-content: center` by default.
- Tiny label has been modified to 24px, mini is the old tiny.

## @orbit-ui/react-buttons [new]

- All `<Button />` should now use this package instead of "semantic-ui-react".
- Added support for `naked` button. https://github.com/gsoft-inc/sg-orbit/issues/93
- Added `ghost` prop instead of specifying manually a CSS class.
