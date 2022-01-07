This section will give you an overview of the codebase organization, its conventions, and the implementation.

## Top-Level Folders

* `src`: contains all the source code for the production-ready electron app
* `test`: Jest configuration and some code that allows to set up the platform modules so that the application can run in JSDOM.  
Code of this folder might reach into `src`.
* `storybook`: Storybook configuration and some code that sets up the platform modules so that the application can run in the browser.  
Code of this folder might reach into `src` and `test`.
* `playwright`: Some utils for Logic and Visual Regression Tests executed by Playwright (see [Testing](https://github.com/pkerschbaum/file-explorer/wiki/Testing)).  
Code of this folder might reach into `src`, `storybook` and `test`.
* `scripts`: a bunch of TS/JS scripts used by package.json scripts, related to tooling.

## Source Code Organization (Folder `src`)

* `base`: *Domain-free* utilities used throughout the application. Domain-free means that none of the code located in this folder should refer to the file explorer project.
* `domain`: *Domain-specific* stuff used throughout the application.
* `platform`: For testing purposes, it must be possible to run the application in environments where Electron and NodeJS APIs are not available (e.g. Storybook stories running in the browser).  
To enable that, all code which interacts with APIs specific to the platform - e.g. NodeJS `fs` module, Electron `shell` module, ... - are put at the "boundaries" of the application in the form of "platform modules". Each platform module must have at least a production-ready implementation and a fake implementation. E.g., the `PlatformFileSystem` - the platform module interacting with the file system - has a production variant built on top of NodeJS and Electron modules, and a fake variant interacting with an in-memory file system (and thus, runnable in the browser).  
Contributors should pay attention to put code in platform modules only if absolutely necessary, since the tests (see [Testing](https://github.com/pkerschbaum/file-explorer/wiki/Testing)) will use the fake variants and thus, every code put into the production variants of platform modules is untested (at least until some kind of End-to-End tests are setup, see [Roadmap](https://github.com/pkerschbaum/file-explorer/wiki/Roadmap)).
* `global-cache`: The application interacts with state which is *owned by external entities*.  
E.g., files are actually stored on the disk (hard-drive, SSD, ...). For displaying purposes, the application reads from the disk and keeps an internal copy of the files. It is useful to think for that kind of interactions in terms of _caching_ - the files shown are just a representation of the state on the disk from a previous point in time.  
This is why, naturally, all problems related to caching affect the application - e.g., the files can become stale (since they can change on the disk while they are displayed by the application) and mutations *must* happen on the disk (it would not have any effect to just change files in the application but not on the disk).  
The `global-cache` uses [`react-query`](https://react-query.tanstack.com/) to interact with external state.
* `global-state`: State of the application used throughout the entire app. It is implemented using [`@reduxjs/toolkit`](https://redux-toolkit.js.org/).
* `operations`; This folder contains stateless business logic. It makes use of `platform` modules, the `global-cache`, and the `global-state`.
* `ui`: The UI of the application. It is implemented using [React](https://reactjs.org/).
* `static`: Static assets.

<img src="https://github.com/pkerschbaum/file-explorer/blob/main/docs/20220106-code-organization-diagram.png" alt="code organization diagram" width="600" style="display: block" />

[Source (excalidraw.com)](https://excalidraw.com/#json=KBXHVDrPr_ACkBgzcdZAZ,_KAcfAKOvBurJgGQl49c5A)