@orbit-ui/react-search-input

- Fix the RemoteSearchInput `defaultResultsFetcher` to remove the spread of `requestOptions` object. Instead the object is pass straight to the fetch API as options.