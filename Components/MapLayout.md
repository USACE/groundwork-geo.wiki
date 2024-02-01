#### Import

`import { MapLayout } from "@usace/groundwork-geo"`

The `MapLayout` component wraps the Cesium globe and provides the ability to add toolbars and sidebars via props. This means you can write custom tools and add them to the toolbar alongside the out of the box tools that come with Groundwork-Geo. Now, you don't _have to_ add tools to these locations, you can build your UI however you like, it just means you can.

Typically you would use the [[HorizontalToolbar]] as the base for a custom toolbar that you can supply to any of the toolbar props below and the [[Sidebar]] as the basis for your component in the `leftSidebar` prop.

#### Props

| Name            | Type      | Default | Description                                                                                                                                                                 |
| --------------- | --------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `topToolbar`    | Component | `null`  | A React component that will sit above the map, positioned along the top edge.                                                                                               |
| `bottomToolbar` | Component | `null`  | A React component that will sit above the map, positioned along the bottom edge.                                                                                            |
| `rightToolbar`  | Component | `null`  | A React component that will sit above the map, positioned along the right edge.                                                                                             |
| `leftSidebar`   | Component | `null`  | A React component that will sit to the left of the map canvas, rather than overlay the map, components in the left Sidebar will resize the map canvas as they change width. |
| `theme`         | object    | `null`  | A custom theme for the UI, see [[Themes]] for more info.                                                                                                                    |

#### Example

To actually create a map on the page, provide the [[Globe]] component as the child to MapLayout.

```
<MapLayout leftSidebar={<LeftSidebar />} topToolbar={<TopToolbar />}>
  <Globe
    onMount={handleGlobeMount}
    initialPosition={{
      lon: -94.566709,
      lat: 39.08714,
      height: 10000,
      heading: 0,
      pitch: -90,
      roll: 0,
    }}
    layers={layers}
  />
</MapLayout>
```
