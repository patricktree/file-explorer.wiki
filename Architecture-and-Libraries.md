## Styling

[styled-components](https://styled-components.com/) is used to apply CSS to components.

The [`DesignTokenContext.tsx`](https://github.com/pkerschbaum/file-explorer/blob/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/ui/components-library/DesignTokenContext.tsx) makes design tokens (e.g. spacing values, theme background, ...) available via CSS variables (see [MDN "CSS Custom Properties"](https://developer.mozilla.org/en-US/docs/Web/CSS/--*)). You can use these design tokens throughout the whole application.  

If a styled components needs to be styled conditionally, it is recommended to define the property `"styleProps"` and to read from that property via styled components function interpolation ([styled-components.com/docs/basics#adapting-based-on-props](https://styled-components.com/docs/basics#adapting-based-on-props)).  
See e.g. the component `ResourceTileRoot` ([ResourcesGallery.tsx#L275-L309](https://github.com/pkerschbaum/file-explorer/blob/d074d77a2570e85942480f9eff7359a1a6cf43d7/src/ui/resources-gallery/ResourcesGallery.tsx#L275-L309)). It needs to react on `isSelectable` and `isSelected`. Instead of passing these two properties directly to the component, it is given a property `styleProps` which holds these values.  
You _could_ define and pass `isSelectable` and `isSelected` directly to `ResourceTileRoot`. But the problem is that the component being wrapped (in this case, `Box`) might have these properties already defined and if so, would do something with it; this is not unlikely given properties with generic names like `isSelected`.  
Furthermore, styled-components passes through all properties which it knows are valid HTML attributes ([styled-components.com/docs/basics#passed-props](https://styled-components.com/docs/basics#passed-props)). If `is-selected` were a valid HTML attribute, the `isSelected` property would be passed through. This does not happen with `styleProps` (which translates to `style-props`).
