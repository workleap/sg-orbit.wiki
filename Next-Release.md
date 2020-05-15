 ## @orbit-ui/react-components [breaking]

### Popper [new]
- This component is a wrapper on top of [PopperJs](https://popper.js.org/) to make components that pop things. [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)

### Popup [deprecated]
- Use the `<Popper />` component instead. [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)

### DatePickers [breaking]
- Now using the `<Popper />` component instead of `<Popup />` [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)
- Position have changed to match [PopperJs](https://popper.js.org/) positions. Use any of "auto", "auto-start", "auto-end", "top", "top-start", "top-end", "bottom", "bottom-start", "bottom-end", "right", "right-start", "right-end", "left", "left-start", "left-end" instead. [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)
- `zIndex` prop is now a number instead of a string [#110](https://github.com/gsoft-inc/sg-orbit/issues/110)
- Handlers no longer provide the `props` as the last argument.

### SearchInput [breaking]
- Renamed `useDefaultResultsFetcher` to `withDefaultResultsFetcher` to avoid confusion with React hooks naming convention.
- Handlers no longer provide the `props` as the last argument.
- Added an `input` prop for TextInput shorthand.

### MultiSelect [breaking]
- Renamed for `TagPicker`
- Handlers no longer provide the `props` as the last argument.
- `searchInput` prop is now a TextInput shorthand.

### TextInput & NumberInput [breaking]
- `className` now render on the actual input instead of the wrapper. To render a class on the wrapper, you should now use the new `wrapperClassName` prop.
- Added `wrapperStyle` prop.

### Select & DropdownMenu [breaking]
- `className` now render on the actual select instead of the wrapper. To render a class on the wrapper, you should now use the new `wrapperClassName` prop.
- Added `wrapperStyle` prop.