## @orbit-ui/react [feature]

- Bump to semantic-ui-react 0.88.1

## @orbit-ui/icons [feature]

- Info icon is making an entry

## @orbit-ui/react-multi-select [patch]

- Monkey patch the Semantic UI React dropdown of version >= 0.88.1 to support space in search input for our [Search-In-Menu](https://react.semantic-ui.com/modules/dropdown/#types-search-in-menu) scenario.

- Open the dropdown when the trigger is focused and the "space" key is down.

- When the dropdown close, the trigger is automatically focus.

## @orbit-ui/react-search-input [patch]

- Tab support was broke. When the input was tab, it was impossible to "tab out"

## @orbit-ui/icons [breaking]

- Removed component specific icons
- Renamed ClearIcon to CancelIcon
- Renamed ArrowIcon to ChevronIcon
- Added ArrowOutlineIcon

## @orbit-ui/react-date-picker [patch]

- Renamed ClearIcon to CancelIcon

## @orbit-ui/react-multi-select [patch]

- Renamed ClearIcon to CancelIcon