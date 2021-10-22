## Packages breaking changes

### Deprecation

* `@orbit-ui/fonts`, `@orbit-ui/foundation`, `@orbit-ui/css-normalize`, `@orbit-ui/react-components` and `@orbit-ui/react` packages have been deprecated and will be deleted soon.
* `@orbit-ui/react-components` have been renamed to `@orbit-ui/components`.
* `@orbit-ui/react` have been renamed to `@sharegate/orbit-ui`.

> ShareGate font is now included in Orbit bundle package. Orbit foundation variables have been replaced by a combination of a theme object and a JavaScript utility function called `createThemeVars()` which dynamically render CSS variables at runtime based on the theme object values.

### Repurposed

* `@orbit-ui/tachyons` have been moved out of Orbit repository (and Orbit bundle package) and repurposed as a legacy package.

> The purpose of `@orbit-ui/tachyons` is to help apps progressively migrate from Tachyons to CSS in JS. The package includes Orbit legacy customized version of the Tachyons atomic CSS library and Orbit legacy CSS normalize. For more information, please have a look at the at [the package documentation](https://github.com/gsoft-inc/sg-orbit-tachyons).

### Addition

* `@orbit-ui/css` is a new package which contains ShareGate font and some CSS to bootstrap an app with Orbit.
* `@orbit-ui/components` and `@sharegate/orbit-ui` packages are also new.

> The [installation instructions](https://orbit.sharegate.design/) have been updated to reflect all these changes. Please have a look.

> All imports for Orbit components should now be done from `@sharegate/orbit-ui` instead of `@orbit-ui/react-components`.

## Foundation breaking changes

* All scales are now expressed with sequential numbers.
  * Orbit Spacing scale is now expressed with sequential numbers from 1 to 13 instead of Nato phonetic alphabet.
  * Orbit Color scales are now expressed with sequential numbers from 1 to 13 instead of 50, 100, 200, 300, ...
  * Orbit Shadows are now expression with sequential numbers from 1 to 4 instead of 100, 200, 300, 400.
* All Orbit foundation variables have been renamed, please have a look at the following documentation.
* Widths and Heights are now using a new Sizing scale instead of the Spacing scale.



