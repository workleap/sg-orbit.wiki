## Breaking changes

### Tokens

- Font-Size subheadline and headline are now 10 and 11.

### Badge

- Badge colour has been changed to alias-accent.

### Documentation

- Tokens are now documented in a single page for ease of use. Some documentation pages have been deleted.

### Normalize

- Normalizing CSS is now made on a component level, except for box-sizing, this will need a way to normalize CSS on your end. [HTML Orbit components]() are not normalized and need to be addressed in your code base.

## Addons

- New Border radii aliases (pill, rounded, circular). It is highly recommended to update your base code to use these as much as possible.
- Focus contrast in darkmode has been revised.
- getColorSchemeClassName is now adding a class that only represents the color-scheme without the `themeName` e.g. `.o-ui-light | .o-ui-dark`.
- Motion tokens are now available in the Token page.
- Some components(Message, Alert, Modal) were not using the right Button variant according to the Button usages rules, this has been fixed.

## Bug fixes

- Image component was not .75 opacity in dark mode due to a regression. This has been fixed.
- TrapFocus was triggering an error on pages with multiple Popovers, when trying to open one after another. This has been fixed.
- Alignment of Popover X button has been updated.
- Box sizing on buttons in certain situations was not applied correctly. This has been fixed.
- Orbit browser support is now aligned with @sharegate/browserslist-config-recommended.
- Various documentation sample updates.
- Some fixes that aims at a better support for mobile in documentation.
- When focused a menu item style has been improved.