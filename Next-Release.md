 ## @orbit-ui/react-multi-select [minor]

- Internal changes, added test ids to the multi-select components to facilitate interaction tests.
- MultiSelectDropdown now bind is global events in `componentDidMount` and in `componentDidUpdate` when the `open` props value is updated
- Updated how the search input is autofocus after the dropdown is open
- The trigger button now have a `disabled` attribute when the component is disabled
- The dropdown now close on blur

 ## @orbit-ui/react-date-picker [major]

- Bump the [react-dates](https://www.npmjs.com/package/react-dates) dependency to 21.2.0
- Fixed a regression where hovering the disabled date range picker would show an hover state
- The date pickers close on blur
- When a date picker close, the input is focused
- When disabled, a date picker can have focus
- The [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) is now used to calculate the height of the input.

## @orbit-ui/react-search-input [patch]

- Internal changes, added test ids to the `<SearchInputController />` component to facilitate interaction tests.
- The `event` that caused the search is now provided as the first argument of the `<SearchInput />` `onSearch` handler.
- When a remote call fail, `<RemoteSearchInput />` will show the no results message instead of throwing an exception.
- Added `closeOnBlur` and `closeOnOutsideClick` props

## @orbit-ui/react-components-shared [minor]

- The `useHandlerProxy` utility function now accept an `optional` parameter default to true.
- Added the `DOMEventListener` component to subscribe / unsuscribe to global DOM events

## @orbit-ui/popup [major]

- Full rewrite

## @orbit-ui/tachyons [patch]

- Box Shadow 4 was not rendering anymore, making every shadow-4 elements shadowless

## @orbit-ui/semantic-ui-theme [patch]

- Message component dismiss icon hover colour adjustment