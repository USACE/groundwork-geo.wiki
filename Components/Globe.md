## `component` Globe <span float="right">[see source](https://github.com/USACE/groundwork-geo/blob/main/lib/components/Globe.jsx)</span>

Globe renders the DOM element that will be handed to the Cesium library to own for adding the globe to the page.

The resulting element is absolutely positioned snapping each side to 0, which means it will take the size of the closest [positioned](https://developer.mozilla.org/en-US/docs/Web/CSS/position) parent element, so should be used in conjunction with a container set to the size you want to use for rendering the map.

`import { Globe } from @usace/groundwork-geo;`

### Props

| Name              | Type                            | Default     | Description                                                                                                                                                                                                        |
| ----------------- | ------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `onMount`         | function                        | `undefined` | Callback that will be called when the globe is initalized. Will be called with the instance of the [Cesium.Viewer](https://cesium.com/learn/cesiumjs/ref-doc/Viewer.html?classFilter=Viewer) as the first argument |
| `options`         | object                          | `{}`        | See the [Cesium Docs](https://cesium.com/learn/cesiumjs/ref-doc/Viewer.html#.ConstructorOptions) for more information on available options                                                                         |
| `layers`          | [ [[Layer]] or [[LayerGroup]] ] | `[]`        | Array of layers to add to the map, can include [[LayerGroup]]s and [[Layer]]s.                                                                                                                                     |
| `initialPosition` | [[Position]]                    | `null`      | Set the initial camera position, the map will fly to that location on load.                                                                                                                                        |
