## First things first: Get familiar with the codebase and architecture

Read the wiki pages
* [Codebase Overview](https://github.com/pkerschbaum/file-explorer/wiki/Codebase-Overview)
* [Codebase Principles and Styleguide](https://github.com/pkerschbaum/file-explorer/wiki/Codebase-Principles-and-Styleguide)
* [Architecture and Libraries](https://github.com/pkerschbaum/file-explorer/wiki/Architecture-and-Libraries)

## Development Environment

### Operating System

All of the options below should work:

* Windows
* Ubuntu
* Mac OS (with or without Apple Silicon CPU)
* WSL2 Ubuntu (with [WSLg support](https://docs.microsoft.com/en-us/windows/wsl/tutorials/gui-apps))

### Prerequisites

Follow the "Prerequisites" installation guide of [microsoft/vscode/wiki/How-to-Contribute#prerequisites](https://github.com/microsoft/vscode/wiki/How-to-Contribute#prerequisites).

For the NodeJS version to use, please refer to the file [.nvmrc](https://github.com/pkerschbaum/file-explorer/blob/main/.nvmrc) file of this project. This is the version of NodeJS the project should be developed with.  
It is recommended to use [nvm](https://github.com/nvm-sh/nvm) and run `nvm use`, this will automatically switch to the NodeJS version mentioned in `.nvmrc`.

### IDE

It is recommended to install plugins for the following libraries/technologies:
* ESLint
* Prettier
* Styled-Components
* React/JSX

It is recommended to enable ESLint autofix and Prettier format "on save" for the IDE in use.  
Prettier, and the ESLint rules related to codestyle, will then automatically format&structure the code on save.

## Setup, Run, Build

### Setup

```sh
yarn
```

### Run

Development mode of the Electron app:

```sh
# compile & watch (i.e. automatic reload on file changes)
yarn start
```

Electron applications have 2 processes (some have even more!): the "main" process and the "renderer" process. You can read more about that in the [section "Process Model" of the Electron documentation](https://www.electronjs.org/docs/latest/tutorial/process-model).  
One thing you should know is that the watcher of `yarn start` does only reload _the renderer process_ on file changes. So if you are working on stuff happening in the main process (should be the exception, e.g. window handling or some IPC handler), then you can type `rs` in the terminal you started `yarn start` in.  
This reloads the entire application.  
Furthermore, you can reload just the UI using the shortcut `CTRL+SHIFT+R`.

Instead of running the Electron application, Storybook can be used for development.  
This is useful for two reasons:
* you can render just parts of the application
* the UI is isolated from the actual system (in-memory file system instead of real file system, etc.)

```sh
yarn storybook
```

For fast feedback while doing large-scaled code changes (e.g. refactoring), you might want to not run the Electron app or Storybook but instead run the TypeScript compilation watcher only:

```sh
yarn compile:watch
```

### Build

Create a packaged version of the application for the current OS:

```sh
yarn package
```

This will produce a directory "out" which contains the production build of the app.

## Run tests

### Unit Tests

```sh
yarn test:unit
```

### Logic and Visual Regression Tests

First note that Logic Tests and Visual Regression Tests need the Storybook server running.

Depending on what should be accomplished, one of the following approaches should be taken:
* If one does not expect any change of the application and just wants to validate that no regression occured, one should first build the Storybook UI (`yarn build-and-serve-storybook`) and then run all Playwright tests in headless mode (`test:pw`).
* If one does iterate on the application or on a Playwright test case, one should run the development version of storybook (`yarn storybook`), focus on the specific test case (via [`test.only`](https://playwright.dev/docs/test-annotations#focus-a-test)) and run the test with "`update-snapshots`" activated (`yarn test:pw:update`).  
Please note that the actual resolution/pixel-ratio of the development machine might produce baseline screenshots which are not compatible with other development machines or the CI/CD. That's why it is recommended to let the headless mode of Playwright produce the screenshots which are checked into the repository afterwards (since the headless version has a fixed resolution/pixel-ratio).

## Sending a Pull Request

Make sure the following is true:

* No compilation errors (`yarn compile`)
* No linting errors or warnings (`yarn lint`)
* Code is formatted (`yarn format`)
* Unit Tests do not fail (`yarn test:unit`)
* Logic and Visual Regression Tests do not fail (`yarn build-and-serve-storybook` && `yarn test:pw`)