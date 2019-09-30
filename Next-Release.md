 ## @orbit-ui/react-multi-select [patch]

- Internal changes, added test ids to the multi-select components to facilitate interaction tests.
- MultiSelectDropdown now bind is global events in `componentDidMount` and in `componentDidUpdate` when the `open` props value is updated
- Updated how the search input is autofocus after the dropdown is open

 ## @orbit-ui/react-date-picker [major]

- Bump the [react-dates](https://www.npmjs.com/package/react-dates) dependency to 21.1.0

 ## @orbit-ui/tachyons [patch]
- Box Shadow 4 was not rendering anymore, making every shadow-4 elements shadowless