## @orbit-ui/react-components [breaking]

### Popper [new]
- This component is a wrapper on top of [PopperJs](https://popper.js.org/) to make components that pop things. [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)

### Popup [deprecated]
- Use the `<Popper />` component instead. [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)

### DatePickers [breaking]
- Now using the `<Popper />` component instead of `<Popup />` [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)
- `position` and `offset` have been replaced by `upward` and `direction`
- `zIndex` prop is now a number instead of a string [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)
- Handlers no longer provide the `props` as the last argument.

### SearchInput [breaking]
- Renamed `useDefaultResultsFetcher` to `withDefaultResultsFetcher` to avoid confusion with React hooks naming convention.
- Handlers no longer provide the `props` as the last argument.
- Added an `input` prop for TextInput shorthand.
- Fix loading indicator issue when pressing backspace [#378](https://github.com/gsoft-inc/sg-orbit/issues/378)

### MultiSelect [breaking]
- Renamed for `TagsPicker`
- Handlers no longer provide the `props` as the last argument.
- `searchInput` prop is now a TextInput shorthand.

### TextInput & NumberInput [breaking]
- `className` now render on the actual input instead of the wrapper. To render a class on the wrapper, you should now use the new `wrapperClassName` prop.
- Added `wrapperStyle` prop.
- Fixed an issue where an input in error would apply a transparent background instead of a white one.

### DropdownMenu [breaking] - Renamed to Dropdown (sorry)
- `className` now render on the actual select instead of the wrapper. To render a class on the wrapper, you should now use the new `wrapperClassName` prop.
- Added `wrapperStyle` prop.
- `DropdownMenu.Item` shouldn't be use anymore, use `DropdownMenu.LinkItem` or `DropdownMenu.ButtonItem` instead.

### Select [breaking]
- `className` now render on the actual select instead of the wrapper. To render a class on the wrapper, you should now use the new `wrapperClassName` prop.
- Added `wrapperStyle` prop.
- Support for actions have been removed. As far as we know it wasn't used by any apps and the designers will not add them future designs.

## @orbit-ui/semantic-ui-theme [breaking]

### Foundations [minor]
- Cloud 50 was too light, it's now #F0F1F3. [377](https://github.com/gsoft-inc/sg-orbit/issues/377)

### Icons [minor]
- Updated both the close 24 and 32 icon in order to have them take more space. This might impact the look of some of your features. Keep an eye open.

### Label [minor]
- When no text is present in a label the icon size is using a more sensitive sizing chart. tl;dr the icon is bigger.

### Checkbox [minor]
- Added focus and active states to all of the checkbox [189](https://github.com/gsoft-inc/sg-orbit/issues/189)

### Select [minor]
- Added focus and active states to all of the selects. [189](https://github.com/gsoft-inc/sg-orbit/issues/189)
- Added a differentiation between an hovered item and selected via keyboard style.
- Transparent Select is now following it's own sizing scale, making it similar to a dropdown menu.

### Button [Breaking]
- Added focus and active states to all of the buttons. [189](https://github.com/gsoft-inc/sg-orbit/issues/189)
- Added a new button size in order to accommodate cases where buttons were the same size of their parent. This is for internal use only.
- When no text is present in a button the icon size is using a more sensitive sizing chart. tl;dr the icon is bigger.
- There was inconsistencies between a Button and a Link Button, Link Button now follows the Button color logic. Default is marine, Primary is colored(from default), secondary is lighter. Basic is no more, use default instead.

## Foundations [Breaking]
- Pseudo hover class was not following the philosophy of Atomic CSS. We fixed it by splitting the pseudo hover and focus class. Giving more granular control to the user. e.g. `hover-white` is now only modifying the hover state of an element, if you need, and should, a focus state please use `focus-white`. Focus and hover should be different as they are a different state. Please refer to the guidelines provided when in doubt.