## @orbit-ui/semantic-ui-theme [breaking]

- The default height of an Input is now 40px. To have a height of 48px, you must specify `size="large"`.

## @orbit-ui/react-search-input [breaking]

- A search input is not fluid by default anymore. The `fluid` prop can be specified to have a fluid search input.

## @orbit-ui/react-input [new]

- All `<Input />` should now use this package instead of "semantic-ui-react".
- All input should use the `transparent` prop instead of specifying `className="transparent"`