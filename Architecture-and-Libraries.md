## Styling

[styled-components](https://styled-components.com/) is used to apply CSS to components.

The [`DesignTokenContext.tsx`](https://github.com/pkerschbaum/file-explorer/blob/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/ui/components-library/DesignTokenContext.tsx) makes design tokens (e.g. spacing values, theme background, ...) available via CSS variables (see [MDN "CSS Custom Properties"](https://developer.mozilla.org/en-US/docs/Web/CSS/--*)). You can use these design tokens throughout the whole application.  

If a styled components needs to be styled conditionally, it is recommended to define the property `"styleProps"` and to read from that property via styled components function interpolation ([styled-components.com/docs/basics#adapting-based-on-props](https://styled-components.com/docs/basics#adapting-based-on-props)).  
See e.g. the component `ResourceTileRoot` ([ResourcesGallery.tsx#L275-L309](https://github.com/pkerschbaum/file-explorer/blob/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/ui/resources-gallery/ResourcesGallery.tsx#L275-L309)). It needs to react on `isSelectable` and `isSelected`. Instead of passing these two properties directly to the component, it is given a property `styleProps` which holds these values.  
You _could_ define and pass `isSelectable` and `isSelected` directly to `ResourceTileRoot`. But the problem is that the component being wrapped (in this case, `Box`) might have these properties already defined and if so, would do something with it; this is not unlikely given properties with generic names like `isSelected`.  
Furthermore, styled-components passes through all properties which it knows are valid HTML attributes ([styled-components.com/docs/basics#passed-props](https://styled-components.com/docs/basics#passed-props)). If `is-selected` were a valid HTML attribute, the `isSelected` property would be passed through. This does not happen with `styleProps` (which translates to `style-props`).

## State Management (and related render optimization)

### Global State

As mentioned in [Codebase Overview](https://github.com/pkerschbaum/file-explorer/wiki/Codebase-Overview), [`@reduxjs/toolkit`](https://redux-toolkit.js.org/) (also called RTK) is used for global state.  
RTK provides a hook `useSelector` which takes a selector: a function which, given the entire global state, selects only a portion of that state. Any component using that hook only rerenders if the value returned by the selector changes. This can also be seen as a component "subscribing" to the portion of state returned by the selector.

That's why it is recommended to select _as deep as possible_ in order to minimize rerenders caused by state changes. In this codebase no component uses the `useSelector` hook directly; instead, a bunch of hooks is exported by the `global-state` slices, see e.g. [explorers.hooks.ts](https://github.com/pkerschbaum/file-explorer/blob/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/global-state/slices/explorers.hooks.ts). And these hooks select as deep as possible.  
This is a bit of boilerplate, but worth the improved performance. It also makes the usage of global state very explicit - components call something like `useIdOfFocusedExplorerPanel` instead of `useGlobalState` or `useSelector` with a selector.

If any transformation must be applied to the selected state, this must be done _outside_ of the selector. See e.g. [`useCwdSegments` of explorers.hooks.ts#L18-L21](https://github.com/pkerschbaum/file-explorer/blob/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/global-state/slices/explorers.hooks.ts#L18-L21), which applies a `.filter` on the returned array outside of the selector. `.filter` returns a new array, so applying it inside of the selector would render a component using that hook on every global state change.

### Shared State

There are many instances of state in the application which should be made available to _a subtree_ of the React application. This is referred to as "shared state".  
It is implemented with an approach very similar to RTK, using [Immer](https://github.com/immerjs/immer) and [use-context-selector](https://github.com/dai-shi/use-context-selector). See e.g. [CwdSegmentState.context.tsx](https://github.com/pkerschbaum/file-explorer/blob/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/ui/cwd-segment-context/CwdSegmentState.context.tsx).

## File System Operations

This project does not use the NodeJS `fs` module directly to perform file system operations. Instead, it uses the same basis as [microsoft/vscode](https://github.com/microsoft/vscode) does.  
They built an abstraction on top of the NodeJS `fs` module using URIs (like `file:///home/userdirectory/myfile.txt`) and a `FileService` which has a nice API. Maybe even more important is that this abstraction handles some nasty edge cases on specific platforms (see e.g. [microsoft/vscode/src/vs/platform/files/node/diskFileSystemProvider.ts#L310-L325](https://github.com/microsoft/vscode/blob/c393048b98a11880ccd54a8964a449a6cc6508bd/src/vs/platform/files/node/diskFileSystemProvider.ts#L310-L325)).

Reusing the basis of [microsoft/vscode](https://github.com/microsoft/vscode) is enabled by the module [@pkerschbaum/code-oss-file-service](https://www.npmjs.com/package/@pkerschbaum/code-oss-file-service). That module contains all file-system-related things extracted from [microsoft/vscode](https://github.com/microsoft/vscode) and is updated at times from upstream - gaining all new features and bug fixes done by [microsoft/vscode](https://github.com/microsoft/vscode)!

## File Icons

Similar to the File System Operations, this project reuses the file icons logic from [microsoft/vscode](https://github.com/microsoft/vscode). This is enabled by the module [@pkerschbaum/code-oss-file-icon-theme](https://www.npmjs.com/package/@pkerschbaum/code-oss-file-icon-theme).  
Thus, this file explorer benefits from the huge file icon theme ecosystem evolving around VS Code: one can just download _any_ VS Code file icon theme and extract it into the folder [file-explorer/src/static/icon-theme](https://github.com/pkerschbaum/file-explorer/tree/076c16d3f718f36458487d9695d3580ae916d6eb/src/static/icon-theme); then, it must be added to the list of available themes here: [file-explorer/src/domain/constants.ts](https://github.com/pkerschbaum/file-explorer/blob/076c16d3f718f36458487d9695d3580ae916d6eb/src/domain/constants.ts).

## Libraries & Tools we use

### UI

* [react](https://reactjs.org/): UI
* [styled-components](https://styled-components.com/): styling
* [electron](https://www.electronjs.org/): cross-platform desktop apps
* [react-aria](https://react-spectrum.adobe.com/react-aria/): used for the custom component library (see [file-explorer/src/ui/components-library](https://github.com/pkerschbaum/file-explorer/tree/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/ui/components-library))
* [framer-motion](https://www.framer.com/motion/): animations
* [@mui/icons-material](https://mui.com/components/material-icons/): icons
* [react-virtual](https://react-virtual.tanstack.com/): virtualized lists

### State & Cache

* [@reduxjs/toolkit](https://redux-toolkit.js.org/): global state
* [react-query](https://react-query.tanstack.com/): global cache
* [immer](https://immerjs.github.io/immer/) and [use-context-selector](https://github.com/dai-shi/use-context-selector): shared state

### Development & Testing

* [ESLint](https://eslint.org/), [Prettier](https://prettier.io/), [lint-staged](https://github.com/okonet/lint-staged), [husky](https://github.com/typicode/husky)
* [Storybook](https://storybook.js.org/)
* [Jest](https://jestjs.io/)
* [Playwright](https://playwright.dev/)

### Other things

* [dayjs](https://day.js.org/): date&time parsing/manipulation
* [sharp](https://sharp.pixelplumbing.com/): image processing