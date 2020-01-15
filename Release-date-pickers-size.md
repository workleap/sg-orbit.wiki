## @orbit-ui/react-date-picker [breaking]

- Added a `size` prop with "tiny", "small", "medium" and "large" values.
- In Apricot, the actual size of a default date-picker input is 48px, with this release, the default size is of the input becomes 40px. This means that all current DateRangePicker and SingleDatePicker (InlineSingleDatePicker is fine) in Apricot should have a "large" size.