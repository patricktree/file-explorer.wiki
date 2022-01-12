## Linting Rules and Code Formatting

This project has a rich set of ESLint (and TypeScript-ESLint) rules defined for the codebase.  
Also, [Prettier](https://prettier.io/) is configured for the project.

This is done for the following reasons:
* **Ensure a coherent code base**: Stylistic rules, like the quote style of strings or tabs vs. spaces for indentation, are not defined because one option is "better" than the other. It is about having the _same_ quotes used for strings, having the _same_ indentation used in all files.  
Working in a code base with coherent code style reduces the mental overhead when reading code.
* **Improve the developer experience with Prettier autoformat and ESLint autofix**: Some codestyle configurations, like Prettier itself or the `"import/order"` ESLint rule (defines order and groups of import statements) might feel annoying at the first glance. But these rules can actually _improve_ the developer experience when combined with a development workflow which makes use of Prettier autoformat and ESLint autofix. E.g., if the IDE executes these actions on save, the developer _does not even have to think about_ whether to put a function argument in a new line or where to put import statements. The rules automate annoying tasks.
* **Avoid problematic patterns**: `@typescript-eslint/no-floating-promises` forbids usage of Promise-like values without handling them (via `await`, `.then`, etc.). Such rules are not autofixable and thus put a burden on the developer who must fix the linting error. But for all of these rules there is a good reason why they are defined. E.g., floating promises are in most cases a coding error (the author of the code just forgot to await the promise), and in those cases where one actually does not want to handle a promise (e.g. "fire-and-forget" side-effects), one can use the `void` operator to _emphasize_ that it is not intended to handle that promise.

## TypeScript Strictness

TypeScript is configured with the `strict` flag enabled, and some `@typescript-eslint` rules put additional checks on the TypeScript codebase.

There exist a number of tools to manage common cases of typing (and `@typescript-eslint` linting) issues:
- `check` of [assert.util.ts](https://github.com/pkerschbaum/file-explorer/blob/1b2bf6faf8f29a5b512ff863c98f7428280fadaa/src/base/utils/assert.util.ts) provides utility functions to manage common cases of TypeScript issues, like nullish values, checking if a value is present in an enumeration, etc.  
- `assertIsUnreachable` of [assert.util.ts](https://github.com/pkerschbaum/file-explorer/blob/1b2bf6faf8f29a5b512ff863c98f7428280fadaa/src/base/utils/assert.util.ts) can help TypeScript to narrow down types of values automatically after code branches (`if-elseif` chains, `switch` statements). 
- Sometimes, TypeScript "looses" the type information that some value is non-nullish. E.g. in callbacks, TypeScript might report a variable as nullish, even if the variable was checked for a nullish value before (thus the type was narrowed) and it is _guaranteed_ that the variable has a non-nullish value inside of the callback.  
In such cases, to get rid of TypeScript nullish errors, two common solutions are to wrap the code in an `if` statement which checks the variable again, or to use the non-null TypeScript operator (exclamation mark `!`). But both of these approaches have problems. The `if` statement does not make clear if the value _can_ be nullish inside the callback. The non-null operator (`!`) maybe was put after the variable just because of lazyness and also produces hard-to-read error messages if the condition is not given during runtime ("cannot read property ... of undefined" or similar).  
It is better to use [`tiny-invariant`](https://www.npmjs.com/package/tiny-invariant) in such cases. Just throw a `invariant()` on the variable and proceed. This makes clear to contributors that the condition _must be given_ at that point in time, and if not it _must_ be an error. `tiny-invariant` narrows nullish types to non-nullish down again.

## Code layering

This project enforces code "layers" via the ESLint plugin [`@pkerschbaum/eslint-plugin-code-import-patterns`](https://www.npmjs.com/package/@pkerschbaum/eslint-plugin-code-import-patterns). See [file-explorer/.eslintrc.js#L107-L266](https://github.com/pkerschbaum/file-explorer/blob/43a9b39d22ce801299a318ca387e2dbec461d636/.eslintrc.js#L107-L266).  
For example, no UI code should import icons from [@mui/icons-material](https://mui.com/components/material-icons/) (the icon library used for this project) directly; instead, they should be imported from [file-explorer/src/ui/components-library/icons.tsx](https://github.com/pkerschbaum/file-explorer/blob/43a9b39d22ce801299a318ca387e2dbec461d636/src/ui/components-library/icons.tsx) because this file will normalizes the font size of all icons and also, replacing all icons in the application is easier if one file defines all icons.

This approach was inspired by the VS Code OSS project which applies a very similar strategy, see [vscode/.eslintrc.json#L67](https://github.com/microsoft/vscode/blob/e2c0dc0eb2bd28d441b21e1f7ff43a4eb803f01f/.eslintrc.json#L67).

## Conservative addition of new JS modules

The ESLint rule [`@pkerschbaum/eslint-plugin-code-import-patterns`](https://www.npmjs.com/package/@pkerschbaum/eslint-plugin-code-import-patterns) not only enforces certain code layers but also does not allow to import any JS module (i.e. NPM package, node module) if not allowed by the ESLint configuration.  
This approach forces the maintainers to think explicitly about where a new JS module is intended to be used. For example, NodeJS- and Electron-based JS modules should _only_ be used in the `platform` modules, because they must be encapsulated in order to allow the file explorer to run in different environments (e.g. Storybook; see also [Codebase Overview#source-code-organization-folder-src](https://github.com/pkerschbaum/file-explorer/wiki/Codebase-Overview#source-code-organization-folder-src)). Likewise, JS packages that depend on browser APIs should only be used in the `ui` folder.