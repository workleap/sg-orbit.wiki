## @orbit-ui/react-components [breaking]
### Input [deprecated]
- Use `<TextInput />` instead for all your existing `<Input />` components.

### TextInput [new]
- New input component that support `text`, `password` and `email` [types](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Form_%3Cinput%3E_types).

### NumberInput [new]
- New input component for numbers. Use this component instead of `<Input type="number` />.

### MultiSelect [patch]
- Fixed Multi-Select items padding between the remove button and the right corner of the label.

### DropdownMenu [new]
- New menu component. Use this component instead of `Dropdown />`.

## @orbit-ui/semantic-ui-theme [minor]

### Date Picker [minor]
- Fixed a bug where large date picker text was too long in some date choice. [#308](https://github.com/gsoft-inc/sg-orbit/issues/308)

### Checkbox [minor]
- Fixed a bug where the spacing between a medium checkbox was bigger than on a large. They all have a 8px margin now. [#308](https://github.com/gsoft-inc/sg-orbit/issues/304).

### Label [minor]
- Fixed a bug where a label containing an avatar or icon was not following our padding scale [#306](https://github.com/gsoft-inc/sg-orbit/issues/306).
- Fixed a bug where a label text was wrapping when too long. [#307](https://github.com/gsoft-inc/sg-orbit/issues/307)

### Select [minor]
- Fixed a bug where loading state was not rendering correctly in inline selects. [#325](https://github.com/gsoft-inc/sg-orbit/issues/325).
- Added a transparent property which removes a Select border and left padding, this is similar to a transparent input. [#323](https://github.com/gsoft-inc/sg-orbit/issues/323)

### Button [minor]
- Fixed a bug where a button rendered as a link was not showing correctly in Safari. [#327](https://github.com/gsoft-inc/sg-orbit/issues/327)
