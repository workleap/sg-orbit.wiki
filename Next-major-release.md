## @orbit-ui/react-components [breaking]

### Shorthands deprecation
Shorthands have been deprecated. Shorthands were a way of defining a component with a shorter way. This is still possible to define partial sub component through "composition". For exemple a `<TextInput />` component still accept a Button with a minimal set of props and take care of the rest. Instead of shorthands we now call it "composition". What have been deprecated is the ability to define what use to be a shorthand with an alternate syntax like an object literal. We did feel like it was a cool feature but while the toolkit becomes more mature we discovered limitations that we were not willing to deal with. Since it was not widely used, we decided to remove it instead of working through the constraints that comes with it.

### Rework of Tag, Label & Count components
Tag, Label & Count components have been replaced by Tag (very different) & Badge [breaking]
* A Tag component is what was a Label component with a few changes.
* A Badge is a new component which replace the former Tag  and Count components (and do more)
* Label doesn't exist anymore since it was confusing. In HTML, a label is supposed to be a text associated with an input element.

### Other global changes
- `autofocus` prop have been renamed to `autoFocus`

### Badge [new]
- Replace the former Tag component version representing a dot and the Count component.

### Lozenge [new]
- New textual badge mainly used to show a status.

### Popper [breaking]
- Removed `toggleHandler` prop from AutoControlledPopper.

### Button [breaking]
- `tag` & `label` have been replace by `badgeLeft` and `badgeRight`.
- A button shouldn't be used as an actionnable Tag anymore (Group Purpose), render a Tag component as a `button` instead.
- `icon` & `iconPosition` have been replace by `iconLeft` and `iconRight`. For a button rendering a standalone icon, use an IconButton instead.
- `primary` & `secondary` props have been replaced by `color="primary"` and `color="secondary"`.
- `basic` prop have been replaced by `variant="outline"`.
- `ghost` and `link` have been replaced by `variant="ghost"` and `variant="link"`. 

### ButtonGroup [breaking]
- Full rewrite

### ToggleButton [new]
- Button with a selected state.

### ToggleButtonGroup [new]
- Toggle buttons group allowing exclusive or multiple selection.

### Count [deprecated]
- Use an inline Badge instead.

### Tag (previously called Label) [breaking]
- `circular` variant is not supported anymore. Use a Badge instead.
- `naked` is not supported anymore since you don't need it after we rewrote the whole CSS. Remove the prop and it should still render the same.
- `icon` & `iconPosition` have been replace by `iconLeft` and `iconRight`.
- `tag` & `label` have been replace by `badgeLeft` and `badgeRight`.
- `compact` is not supported anymore.
- `basic` have been replace by a `variant` prop. The equivalent of `basic` is now `variant="outline"`.
- Cannot be embedded into another component, use a Badge instead.
- Removed `mini` & `tiny` size.

### Checkbox, Radio, Toggle [breaking]
- `text` prop have been renamed to `label`.

### Toggle -> Switch [breaking]
- Renamed the component to Switch but a Toggle alias have been introduced. Still, we do recommend that you update to Switch since the alias will be deprecated in a future release.
- `checked` have been renamed to `on`.

### Dropdown [breaking]
- The same features and configuration is available with a new super declarative style.
- `title` and `icon` props are not configurable anymore on the Dropdown component. Set a `Dropdown.BasicTrigger` instead.
- Dropdown.Item `icon` prop have been replaced by `iconLeft` and `iconRight`. Replace `icon` by `iconLeft`.

## Foundations [Breaking]
- `outline` class has been removed, please set it in app if needed.
