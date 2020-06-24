## @orbit-ui/react-components [breaking]

### *MAJOR* renaming regarding Tag and Label [breaking]
* A Tag component is what was a Label component with a few changes.
* A Badge is a new component which is more or less like a Tag but not actionnable (e.g. no button)
* Label doesn't exist anynore since it was confusing. In HTML, a label is supposed to be a text associated with an input element.

### Badge [new]
- Replace the former Tag component version representing a dot and the Count component.

### Popper [breaking]
- Removed `toggleHandler` prop from AutoControlledPopper.

### Button [breaking]
- `tag` prop have been renamed to `dot`.
- `label` prop have been renamed to `badge`.

### Count [deprecated]
- Use an inline Badge instead.

### Tag (previously called Label) [breaking]
- `circular` variant is not supported anymore. Use a Badge instead.
- `naked` is not supported anymore since you don't need it after we rewrote the whole CSS. Remove the prop and it should still render the same.
- `icon` & `iconPosition` have been replace by `leftIcon` and `rightIcon`.
- Cannot be embedded into another component, use a Badge instead.
- Removed `mini` & `tiny` size.

### Checkbox, Radio, Toggle [breaking]
- `text` prop have been renamed to `label`.