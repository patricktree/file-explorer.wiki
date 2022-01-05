3 types of tests:

* **Unit Tests:** 
  * Given some module, test the correctness of that module. A "module" can be just a bunch of stateless utility functions as well as a more complicated module with state and complex logic.
  * Examples: 
    * [pkerschbaum/file-explorer/src/base/utils/functions.util.spec.ts](https://github.com/pkerschbaum/file-explorer/blob/28c244fec32c7e8672c96376d00ed17c06db6002/src/base/utils/functions.util.spec.ts)
    * [pkerschbaum/file-explorer/src/operations/global-cache-subscriptions/refresh-resources-of-directory.spec.ts](https://github.com/pkerschbaum/file-explorer/blob/28c244fec32c7e8672c96376d00ed17c06db6002/src/operations/global-cache-subscriptions/refresh-resources-of-directory.spec.ts).
  * Implementation: Jest is used for these kind of tests.
* **Logic Tests:** 
  * Given the _full application_ rendered in a synthetic, headless browser environment, perform actions _like the user would_ and assert the _correctness of the state of the application and its environment_. These tests can propably be put into the category "integration tests", since they assemble the full application and do not leak into implementation details.
  * These tests run fast and 
  * Example: [pkerschbaum/file-explorer/src/ui/actions-bar/ActionsBar.logic.spec.ts#L14-L39](https://github.com/pkerschbaum/file-explorer/blob/28c244fec32c7e8672c96376d00ed17c06db6002/src/ui/actions-bar/ActionsBar.logic.spec.ts#L14-L39)
  * Implementation: Jest+JSDOM is used for these kind of tests.
* **Visual Regression Tests:** 
  * Given the _full application (or parts of the application)_ rendered in a real browser _in some specific state_, assert _the actual UI via visual regression assertions_. Optionally, perform actions like the user would and add additional visual regression assertions.
  * Implementation: Cypress is used for these kind of tests.

Both Logic Tests and Visual Regression Tests render the application (or parts of the application) on a synthetic "fake" platform.  
I.e. all the platform modules (file system, persistent storage, ...) are replaced by fake implementations. E.g., the fake file system is a in-memory file system providing the full file system API.