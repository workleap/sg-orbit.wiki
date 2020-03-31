## Dependencies	
- We moved from [styled-jsx](https://github.com/zeit/styled-jsx) to basic CSS stylesheet for custom styling. The dependency to styled-jsx have been removed. [#146](https://github.com/gsoft-inc/sg-orbit/issues/146)
- Removed `classnames` dependency.

## @orbit-ui/semantic-ui-theme [minor]
### Button
- A button now render as `inline-flex` instead of `flex`.
- Added theming for `link` button. [#239](https://github.com/gsoft-inc/sg-orbit/issues/239)

### Input
- Input element follows a new padding scale (small : 16, medium: 20, large:  24). [#196](https://github.com/gsoft-inc/sg-orbit/issues/196)
- Input element containing an icon or button follows a new padding scale based on the icon/button size. [#196](https://github.com/gsoft-inc/sg-orbit/issues/196)
- Input font size is now incremental s: 14, m: 16, l: 18. [#196](https://github.com/gsoft-inc/sg-orbit/issues/196)

### Select
- Select element follows a new padding scale (small : 16, medium: 20, large:  24). [#271](https://github.com/gsoft-inc/sg-orbit/issues/271)
- Select font size is now incremental s: 14, m: 16, l: 18. [#271](https://github.com/gsoft-inc/sg-orbit/issues/271)
- Indeterminate square size is now proportional to it's parent. [#285](https://github.com/gsoft-inc/sg-orbit/issues/285)
- Fixed an alignment issue with Indeterminate checkbox when not default size. [#285](https://github.com/gsoft-inc/sg-orbit/issues/285)
- Fixed an alignment issue with radio button. [#286](https://github.com/gsoft-inc/sg-orbit/issues/286)
- Fixed a bug where Multiple values select expand to infinite instead of wrapping [#286](https://github.com/gsoft-inc/sg-orbit/issues/265)

## @orbit-ui/react-components [minor]
### Button [minor]
- Added support for `link` button. [#239](https://github.com/gsoft-inc/sg-orbit/issues/239)

## @orbit-ui/tachyons [breaking]
- Removed `links.css` module since it's conflicting with Semantic UI theme. [#239](https://github.com/gsoft-inc/sg-orbit/issues/239)
- Added `auto` selectors for paddings and margins [#146](https://github.com/gsoft-inc/sg-orbit/issues/146)
- Added shadows on `hover` and `focus` [#295](https://github.com/gsoft-inc/sg-orbit/issues/295)