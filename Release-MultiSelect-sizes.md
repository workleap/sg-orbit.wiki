## @orbit-ui/semantic-ui-theme [breaking]

- The default height of an Input is now 40px. To have a height of 48px, you must specify `size="large"`.
- **An input icon no longer have a default width & height. You should use the `<Input />` from "@orbit-ui/react-input" and provide an icon component instance to the `icon` property of the Input e.g. `<Input icon={<MagnifierIcon className="w6 h6" />} />`**

## @orbit-ui/react-search-input [breaking]

- A search input is not fluid by default anymore. The `fluid` prop can be specified to have a fluid search input.
- Inner components are now imported from "@orbit-ui" instead of "semantic-ui-react".

## @orbit-ui/react-date-picker [minor]

- Inner components are now imported from "@orbit-ui" instead of "semantic-ui-react".

## @orbit-ui/react-multi-select [minor]

- Inner components are now imported from "@orbit-ui" instead of "semantic-ui-react".

## @orbit-ui/react-input [new]

- All `<Input />` should now use this package instead of "semantic-ui-react".
- All inputs should use the `transparent` prop instead of specifying `className="transparent"`
***
