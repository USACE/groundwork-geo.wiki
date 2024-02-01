Classes extending `Layer` provide some useful ways to create and manage layers on the map with a more uniform API than the native Cesium objects.

## `class` - Layer

`import { Layer } from "@usace/groundwork-geo";`

Layer is the base class used for all layer types, not typically used outside of internal use, but if you need to create a custom layer type you can import it and extend it.

The layer class handles options shared by all of the layer types:

#### Base Options

| Name         | Type            | Default Value | Description                                                                                                                                         |
| ------------ | --------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`         | string          | `undefined`   | A unique identifier for the layer, should be unique per map canvas.                                                                                 |
| `icon`       | React.Component | `null`        | A React component icon that will be rendered in the tree next to the layer name if present, and using the layer tree component.                     |
| `name`       | string          | `""`          | The name of the layer shown to the user when exposed via the tree view UI.                                                                          |
| `opacity`    | number          | `1`           | Default opacity of the layer values 0 to 1.                                                                                                         |
| `toggleable` | boolean         | `true`        | Allow users to toggle the layer on and off when using the layer tree.                                                                               |
| `viewer`     | Cesium.Viewer   | `null`        | A reference to a Cesium viewer object, if supplied the layer will be added to the map by default, otherwise the layer can be added at a later time. |
| `visible`    | boolean         | `true`        | Default visibility of the layer on the map.                                                                                                         |

#### Methods

**show()**

Make the layer visible on the map.

---

**hide()**

Remove the layer from the map.

---

**toggle(callback)**

Toggle the current visibility of the layer, i.e. visible -> hidden and hidden -> visible with an optional callback function that will be called with the resulting visibility value as a boolean.

| Arg        | Type     | Description                                                                                                                                                 |
| ---------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `callback` | function | (optional) callback to be called after the visibility has been changed. Will be called with the boolean value of the current visibility state of the layer. |
