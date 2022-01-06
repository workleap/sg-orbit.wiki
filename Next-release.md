## Breaking changes

### ThemeContext

The `ThemeContext` have been split. All the props related to color schemes have been moved to a new `ColorSchemeContext`. Orbit now offer `ThemeContext` and `ColorSchemeContext`. You can access the closest theme context with the `useColorSchemeContext` hook.

### useColorValue

The `useColorValue` hook have been renamed to `useColorSchemeValue`.

## What's new?

The documentation have been modified to include a "Features" root section. The idea is to help a documentation reader quickly understand which features Orbit offers instead of having to deep down in a few specific pages to find them.