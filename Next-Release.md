## Dependencies	
- Removed `react-spring` dependency.

## Styling
- All Orbit UI custom CSS classes not starts with the prefix `.o-ui`

## @orbit-ui/react-components [minor]
### Select [minor]
- Select was not closing when selecting an item with the enter key. This is fixed.
- When selecting an item having an avatar or icons, the item avatar or icons will be displayed in the selected value instead of displaying only the item text. [#277](https://github.com/gsoft-inc/sg-orbit/issues/277)

### Date Picker [minor]
- When opened, the calendar now has a border. [#207](https://github.com/gsoft-inc/sg-orbit/issues/207)

## @orbit-ui/semantic-ui-theme [minor]

### Button [minor]
- When a tag is inside a disabled button it is now loosing some of it's opacity (40%). [#289](https://github.com/gsoft-inc/sg-orbit/issues/289)
- Horizontal padding is now following input and dropdown's logic. [#293](https://github.com/gsoft-inc/sg-orbit/issues/293) *While non breaking this could shorter some buttons and requiring to remove the compact property to follow your design*

### Label [minor]
- Button in Labels are now following a logical scale. [#256](https://github.com/gsoft-inc/sg-orbit/issues/256)
- Horizontal padding is now following input and dropdown's logic. [#293](https://github.com/gsoft-inc/sg-orbit/issues/293)
- Some labels were not using an approved font-size, _looking at you big label_, this is now fixed. [#191](https://github.com/gsoft-inc/sg-orbit/issues/191)

### Select [minor]
- In certain situations when a dropdown was open near a select containing an icon that icon was showing over the opened select, this is now fixed. [#284](https://github.com/gsoft-inc/sg-orbit/issues/284)
- When opened, the dropdown now keeps a border. [#207](https://github.com/gsoft-inc/sg-orbit/issues/207)

### Input [minor]
- Removed Microsoft Edge "x" button suppport since we support clearable inputs anyway. [302](https://github.com/gsoft-inc/sg-orbit/issues/302)

### Count [new]
- New component to associate a quantity with a text or a component. [#280](https://github.com/gsoft-inc/sg-orbit/issues/280)

### Checkbox [minor]
- Added the prop `count` to provide a `<Count />` component. [#280](https://github.com/gsoft-inc/sg-orbit/issues/280)