## Package rename

- @orbit-ui/date-range-picker has been renamed to @orbit-ui/date-picker

## @orbit-ui/date-picker [new]

- Added 2 new components: `SingleDatePicker` & `InlineSingleDatePicker`
- `anchorDirection` and `anchorOffsets` has been renamed to `position` and `offsets`
- DIRECTIONS constants has been replaced by POSITIONS constants

```
ANCHOR_LEFT,
ANCHOR_RIGHT,
ANCHOR_CENTER,
OPEN_DOWN,
OPEN_UP
```

TO

```
TOP_LEFT
TOP_RIGHT
TOP_CENTER
BOTTOM_LEFT
BOTTOM_RIGHT
BOTTOM_CENTER
```

- Added white backgrounds where needed in order to get ready for the holy dark theme

## @orbit-ui/popup [feat]

- The popup now support react portals: https://reactjs.org/docs/portals.html 

## @orbit-ui/react-components-shared [feat]

- Added the `useHandlerProxy` utility function,

## @orbit-ui/semantic-ui-theme [patch]

- Updated colors to support a dark theme

## @orbit-ui/icons [break]

- Calendar icons has been removed from the packages since it's very specific to the date pickers