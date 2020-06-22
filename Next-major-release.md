## @orbit-ui/react-components [breaking]

### *MAJOR* renaming regarding Tag and Label [breaking]
* A Tag component is what was a Label component with a few changes.
* A Badge is a new component which is more or less like a Tag but not actionnable (e.g. no button)
* Label doesn't exist anynore since it was confusing. In HTML, a label is supposed to be a text associated with an input element.

### Popper [breaking]
- Removed `toggleHandler` prop from AutoControlledPopper.

### Button [breaking]
- A button now accept a `dot` prop instead of a `tag` prop.

### Tag (previously called Label) [breaking]
- `circular` variant is not supported anymore. Use a Badge instead.
- `naked` is not supported anymore since you don't need it after we rewrote the whole CSS. Remove the prop and it should still render the same.
- `icon` & `iconPosition` have been replace by `leftIcon` and `rightIcon`.
- Cannot me embedded into another component, use a Badge instead.

### Badge [new]
- Similar to a Tag but doesn't support button and can be embedded into another component.

### Dot [new]
- New Dot component replacing what was the Tag component