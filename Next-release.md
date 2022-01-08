## Breaking changes

### ThemeContext

The `ThemeContext` have been split. All the props related to color schemes have been moved to a new `ColorSchemeContext`. Orbit now offer `ThemeContext` and `ColorSchemeContext`. You can access the closest theme context with the `useColorSchemeContext` hook.

### useColorValue

The `useColorValue` hook have been renamed to `useColorSchemeValue`.

### `close` function render props

Remove the `close` function from Disclosure, DialogTrigger/ModalTrigger and PopoverTrigger render props. Use their respective context instead.

## Bug fixes

### Dialog

The first time a dialog was opened after a full refresh it was closing instantly, causing an unwanted flicker. It's not fixed.

### Popup

Popup components (Menu, Select, Popver, etc..) are not listening anymore to dom events when they are not open.

## What's new?

### Docs

The documentation have been modified to include a "Features" root section. The idea is to help a documentation reader quickly understand which features Orbit offers instead of having to deep down in a few specific pages to find them.

### Not dismissable behavior

DialogTrigger/ModalTrigger and PopoverTrigger do not close anymore on "esc" keydown when dismissable is false

### useId

The implemention of the `useId` hook have been rewritten to use a customm implementation instead of using "@reach/auto-id". The new implementation doesn't trigger a re-render. This is a fine as long as we we don't support SSR. Ultimately we will use React 18 `useId` hook anyway.