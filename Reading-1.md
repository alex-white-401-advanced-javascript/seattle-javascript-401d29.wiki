Node.js
   * Nodejs is an asynchronous event-driven JavaScript runtime.
   * Presents an event loop as a runtime construct instead of as a library
   * In node, there is no start the event loop call
   * Node simply exits the loop when there are no more callbacks to perform

TDD
   * TDD makes debugging easier
   * Three basic steps are: Write a test to fail, write simple code that passes, refactor app code and make sure tests pass
   * key: function(apiKey, fetch) { 
    // Code goes in here
}
$.getJSON as the fetch parameter
In test, pass a fake getJSON() method that always returns a promise for the same data.
This lets us check that the function returns what we expect without making a network call