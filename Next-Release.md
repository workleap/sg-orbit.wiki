## @orbit-ui/react-search-input [patch]

- Fix: RemoteSearchInput `defaultResultsFetcher` `requestOptions` object is not passed properly to the fetch API.
- Fix: A null ref error occurs when trying to focus the search input when the component was show / hide quickly.
- Fix: https://github.com/gsoft-inc/sg-orbit/issues/5

## @orbit-ui/react-date-range-picker [feat]

- Preset icon, arrows and month names are now marine-500
- Spacing adjustment between preset icon and presets
- Added an `allowClear` property with the default value `true`
- Added `ANCHOR_CENTER` directions
- Added an `anchorOffset` property

## @orbit-ui/semantic-ui-theme [patch]

- Added a border of 2px to disabled radios
- Disabled but checked radios are now primary-100 

## @orbit-ui/tachyons [breaking change]

- Line height scale is on par with the design system (lh2 -> lh3, lh3 -> lh4, lh4 -> lh6)

## @orbit-ui/css-normalize [patch]

- Remove Edge and IE clear icon (X) on inputs when they are filled (see https://stackoverflow.com/questions/29396844/remove-x-input-decoration-in-microsoft-edge-formerly-project-spartan)