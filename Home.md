# Using paper-autocomplete with remote source
* DONT set the `source` property
* `remoteSource` property needs to be set to true
* Listen to `autocomplete-change` event to trigger the request to the remote source
* Set suggestions of paper-autocomplete with the results from the request (array) `ex. this.$.autoComplete.suggestions(results);`
* Override the `queryFn` function to ensure that results are return directly without filtering [DOES SEEM TO BE NEEDED ANYMORE]