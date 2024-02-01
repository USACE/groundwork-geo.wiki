## Themes

Groundwork Geo is themeable, right now there is a default theme provided, you can override the theme by building your own theme object and passing it to the [[MapLayout]] component.

Themes follow the following schema, this is the default theme:

```js
{
  colors: {
    sidebar: {
      foreground: "#aaa",
      background: "#15232d",
      selectedForeground: "#fff",
      popoverForeground: "#fff",
      popoverBackground: "#193549",
      popoverBorder: "#406179cc",
    },
    panel: {
      foreground: "#fff",
      background: "#193549",
      resizeHandle: "#234E6D",
    },
    treeview: {
      backgroundHover: "#234E6D",
      hierarchyBorder: "#aaaaaa59",
    },
    toolbar: {
      foreground: "#fff",
      foregroundDisabled: "#aaa",
      background: "#15232d",
      backgroundHover: "#15232d",
      backgroundActive: "#15232d",
      backgroundDisabled: "#15232d",
      inputBackground: "#193549",
      inputForeground: "#fff",
      inputBorder: "#0d3a58",
      inputBorderFocused: "#406179cc",
      searchItemBackground: "#193549",
      searchItemForeground: "#fff",
      searchItemBackgroundHover: "#234E6D",
    },
  },
}
```
