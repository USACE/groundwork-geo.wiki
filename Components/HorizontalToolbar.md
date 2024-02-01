## `component` HorizontalToolbar [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/components/toolbar/HorizontalToolbar.jsx)

HorizontalToolbar groups it's children in a flex container with a configurable justify setting. It also applies the `theme.colors.toolbar.foreground` and `...toolbar.background` colors.

Use to wrap Groundwork or custom tools that you want to add to a toolbar on the map.

`import { HorizontalToolbar } from @usace/groundwork-geo;`

#### Props

| Name             | Type   | Default | Description                                                                                                    |
| ---------------- | ------ | ------- | -------------------------------------------------------------------------------------------------------------- |
| `justifyContent` | string | `start` | Any valid `justify-content` [css directive](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). |
