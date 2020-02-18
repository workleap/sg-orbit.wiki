## @orbit-ui/icons [breaking]
- Deleted a few deprecated icons: `icon-arrow-outline.svg`, `icon-checkmark.svg`, `icon-chevron.svg`, `icon-magnifier.svg` and `arrow-full-icon.svg`
- Moved all icons React components to @orbit-ui/react-icons packages

## @orbit-ui/react-icons [new]
- Contains all React component for official Orbit UI icons
- Added `Icon` and  `MultiVariantIcon` components to standardize icons sizes. 
- All official Orbit UI icons now support a `size` prop. You shouldn't specify dimension classes anymore.

## @orbit-ui/react-date-pickers [minor]
- Updated to use the new icons size & packages.

## @orbit-ui/react-multi-select [minor]
- Updated to use the new icons size & packages.

## @orbit-ui/react-search-input [minor]
- Updated to use the new icons size & packages.

## @orbit-ui/react-button [minor]
- Updated to use the new icons size & packages.

## @orbit-ui/react-label [minor]
- Updated to use the new icons size & packages.

## @orbit-ui/react-input [minor]
- Updated to use the new icons size & packages.

## @orbit-ui/semantic-ui-theme [breaking]
- Updated the components to fit the new icons sizing chart for controls
- Updated the mini label to have the same font-size as a tiny label.
- A mini label is not bold anymore, to have a bold label add the `highlight` prop on the label component.
- Remove "primary" class support for label. Use `naked` and `bg-primary-500` instead.

## @orbit-ui/react-label [minor]
- Added an `highlight` prop

## @orbit-ui/react-components-shared [minor]
- Added sizes constants