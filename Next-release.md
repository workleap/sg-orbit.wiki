## Breaking changes

### ThemeContext

The `ThemeContext` have been split. All the props related to color schemes have been moved to a new `ColorSchemeContext`. Orbit now offer `ThemeContext` and `ColorSchemeContext`. You can access the closest theme context with the `useColorSchemeContext` hook.

### useColorValue

The `useColorValue` hook have been renamed to `useColorSchemeValue`.

### `close` function render props

Remove the `close` function from Disclosure, DialogTrigger/ModalTrigger and PopoverTrigger render props. Use their respective context instead.

## Bug fixes

### Dialog

- The first time a dialog was opened after a full refresh it was closing instantly, causing an unwanted flicker. It's now fixed.

- The Heading had a margin-bottom pushing the next element too far, it has been fixed.

### Popup

Popup components (Menu, Select, Popover, etc..) are not listening anymore to dom events when they are not open.

### Message

When in a narrow container a Message button could overflow it's parent, this is now fixed.

When a button text had more than one word in it an overflow could happen, Message CSS has been rewritten in order to prevent this and behave in a graceful way when in a narrow container.

### ButtonGroup

ButtonGroup items were expanding in height instead of wrapping when in a narrow container, this is fixed.

### Headings

The font weight did not matched the Figma designs. Font weight has been bumped to 600 except in Accordion as 600 is too much.

### Doc

Some background color tokens variables names were wrong, this has been fixed.

## What's new?

### Docs

The documentation have been modified to include a "Features" root section. The idea is to help a documentation reader quickly understand which features Orbit offers instead of having to deep down in a few specific pages to find them.

### Not dismissable behavior

DialogTrigger/ModalTrigger and PopoverTrigger do not close anymore on "esc" keydown when dismissable is false

### useId

The implemention of the `useId` hook have been rewritten to use a customm implementation instead of using "@reach/auto-id". The new implementation doesn't trigger a re-render. This is a fine as long as we we don't support SSR. Ultimately we will use React 18 `useId` hook anyway.

### Tabs

When one or many tabs overflows the Tab component will collapse the overflowing tabs.

It wasn't obvious enough that a tab was hovered, on hover a Tab shows a different border color.