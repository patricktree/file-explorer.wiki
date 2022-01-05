## Operating system

All of the options below should work:

* Windows
* Ubuntu
* Mac OS (with or without Apple Silicon CPU)
* WSL2 Ubuntu (with [WSLg support](https://docs.microsoft.com/en-us/windows/wsl/tutorials/gui-apps)) 

## Prerequisites

Follow the "Prerequisites" installation guide of [microsoft/vscode/wiki/How-to-Contribute](https://github.com/microsoft/vscode/wiki/How-to-Contribute#prerequisites).  
The NodeJS version currently needed for this project is stored in [pkerschbaum/file-explorer/blob/main/.nvmrc](https://github.com/pkerschbaum/file-explorer/blob/main/.nvmrc). It is recommended to use [nvm](https://github.com/nvm-sh/nvm) and run `nvm use`, this will automatically switch to the NodeJS version mentioned in `.nvmrc`.

## Setup, Run, Build

### Setup

```sh
yarn
```

### Run

Development mode of the electron app:

```sh
# compile & watch (i.e. automatic reload on file changes)
yarn start
```

Using Storybook for development is useful for two reasons:
* you can render just parts of the application
* the UI is isolated from the actual system (in-memory file system instead of real file system, etc.)

```sh
yarn storybook
```

For fast feedback while doing large-scaled code changes (e.g. refactoring), you might want to only run the TypeScript compilation watcher:

```sh
yarn tsc-watch
```

### Build

Create a packaged version of the application for the current OS:

```sh
yarn package
```

## IDE

The project uses ESLint and Prettier. It is recommended to enable ESLint autofix and Prettier format "on save" for the IDE in use.  
Prettier, and the code-style-related ESLint rules, will then automatically format&structure the code on save.