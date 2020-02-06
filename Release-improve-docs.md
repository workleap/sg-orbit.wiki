## @orbit-ui/react-button [breaking]

- The `icon` prop now accept an element or shorthand props instead of a bool. Icon should not be defined in button content anymore. [#115](https://github.com/gsoft-inc/sg-orbit/issues/115)
- Added the `iconPosition` prop defaulted to "left". [#115](https://github.com/gsoft-inc/sg-orbit/issues/115)
- The `label` prop now accept an element or shorthand props instead of a bool. [#156](https://github.com/gsoft-inc/sg-orbit/issues/156)
- The `tag` prop now accept an element or shorthand props instead of a bool. [#156](https://github.com/gsoft-inc/sg-orbit/issues/156)
- The `color` prop is not supported anymore, use a `background-color` instead. [#98](https://github.com/gsoft-inc/sg-orbit/issues/98)

## @orbit-ui/react-label [breaking]

- The `button` prop now accept an element or shorthand props instead of a bool. Button should not be defined in label content anymore. [#158](https://github.com/gsoft-inc/sg-orbit/issues/158)
- Added a `tag` prop accepting an element or shorthand props
- Added a `<Tag />` component. This component is basically an alias for `<Label circular empty />`. [#157](https://github.com/gsoft-inc/sg-orbit/issues/157)

## @orbit-ui/tachyons [patch]

- Normalized the hover and focus selectors of products. Which means that `bg-hover-*` is now `hover-bg-*`, `fill-hover-*` is now `hover-fill-*` [#151](https://github.com/gsoft-inc/sg-orbit/issues/151)

## @orbit-ui/react-component-shared [minor]

- Added a `componentName` prop to `throwWhenUnsupportedPropIsProvided` and `UnsupportedSemanticPropError`.

## @orbit-ui/icons [minor]

- Added a `createIconFromExisting` utility function (mostly used internally).

## @orbit-ui/foundation [breaking]

- Removed vendors colors `--outlook`(`#2873BA`), `--sharepoint`(`#2873BA`), `--teams`(`#575AA7`), `--planner`(`#33763A`), `--one-drive`(`#0045F5`).
- `--cloud-50` is now `#F4F6F8`.