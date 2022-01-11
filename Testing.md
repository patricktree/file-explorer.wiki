## Types of tests

This project uses 3 types of tests. Tests are always colocated with the code they test.

* **Unit Tests:** 
  * Classic unit tests: given some module, test the correctness of that module. A "module" can be just a bunch of stateless utility functions as well as a more complicated one with state and complex logic. The tests may reach into implementation details, e.g. mock modules it itself depends on.
  * File extension: `.spec.ts`
  * Advantages: 
    * fast
    * allow to test code paths which are difficult or even impossible to get to with other test types
    * test execution failures often point directly to the issue
  * Disadvantages: 
    * do not represent "real" user interaction
    * might lock a module into its specific implementation (instead of testing the correctness of its API)
  * Examples: 
    * [file-explorer/src/base/utils/functions.util.spec.ts](https://github.com/pkerschbaum/file-explorer/blob/28c244fec32c7e8672c96376d00ed17c06db6002/src/base/utils/functions.util.spec.ts)
    * [file-explorer/src/operations/global-cache-subscriptions/refresh-resources-of-directory.spec.ts](https://github.com/pkerschbaum/file-explorer/blob/28c244fec32c7e8672c96376d00ed17c06db6002/src/operations/global-cache-subscriptions/refresh-resources-of-directory.spec.ts).
  * Implementation: [Jest](https://github.com/facebook/jest) is used for these kind of tests.
* **Logic Tests:** 
  * Given the _full application_ rendered in real browser environment, perform actions _like the user would_ and assert the _correctness of the state of the application and its environment_. These tests can propably be put into the category "integration tests", since they assemble the full application and do not reach into implementation details.
  * File extension: `.logic.spec.ts`
  * Advantages:
    * this setup is very close to the real application built on electron
  * Disadvantages:
    * slower compared to Unit Tests
    * in case of a test execution failure, finding the root cause might take more effort compared to Unit Tests
  * Example: [file-explorer/src/ui/actions-bar/ActionsBar.logic.spec.ts#L40-L68](https://github.com/pkerschbaum/file-explorer/blob/13ffe94bbadcd52474ac50a1bfef05d2e7d2400c/src/ui/actions-bar/ActionsBar.logic.spec.ts#L40-L68)
* **Visual Regression Tests:** 
  * Given the _full application (or parts of the application)_ rendered in a real browser _in some specific state_, assert _the actual UI via visual regression assertions_. Optionally, perform actions like the user would and add additional visual regression assertions. These tests can propably be put into the category "integration tests", since they assemble the full application and do not reach into implementation details.
  * File extension: `.visual.spec.ts`
  * Advantages:
    * this setup is very close to the real application built on electron
    * allows to assert visual aspects of the application (layout, style, etc.)
  * Disadvantages:
    * slower compared to Unit Tests
    * in case of a test execution failure, finding the root cause might take more effort compared to Unit Tests
    * it is difficult to develop Visual Regression Tests which do not suffer from any flakiness. There are many reasons why a newly taken screenshot might differ from the baseline screenshot: Animations did not finish in time; a caret might blink inside of a focused textfield; the UI might show data based on the current time; the Browser might need some time to compute a change (e.g. some CSS Variable changes take time to propagate through the DOM); different machines and machine configurations produce different rendering results.
  * Example: [file-explorer/src/ui/shell/Shell.visual.spec.ts#L15-L27](https://github.com/pkerschbaum/file-explorer/blob/13ffe94bbadcd52474ac50a1bfef05d2e7d2400c/src/ui/shell/Shell.visual.spec.ts#L15-L27)

## Technologies we use

For Unit Tests, [Jest](https://github.com/facebook/jest) is used.

For both Logic Tests and Visual Regression Tests, the UI is assembled using [Storybook](https://storybook.js.org/). [Playwright](https://playwright.dev/) then visits the stories of Storybook with the Chrome browser and executes visual regression assertions.  
Storybook renders the application (or parts of the application) on a synthetic "fake" platform. I.e. all the platform modules (file system, persistent storage, ...) are replaced by fake implementations. Each of those implementations provide the full API of the platform module it implements.  
E.g., the fake file system is a in-memory file system implementation.

## Guiding Principles

* Follow the [Guiding Principles](https://testing-library.com/docs/guiding-principles/) and the [priority of queries](https://testing-library.com/docs/queries/about/#priority) of @testing-library.