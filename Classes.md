## Layers

These classes provide some useful ways to create and manage layers on the map with a more uniform API than the native Cesium objects.

### Layer

`import { Layer } from "@usace/groundwork-geo"`

Layer is the base class used for all layer types, not typically used outside of internal use, but if you need to create a custom layer type you can import it and extend it.

The layer class handles options shared by all of the layer types:

**Base Options**
```
| Option | Default Value | Description |
| --- | --- | --- |
| `id` | `undefined` | A unique identifier for the layer, should be unique per map canvas. |
| `icon` | `null` | A React component icon that will be rendered in the tree next to the layer name if present, and using the layer tree component. |
| `name` | `""` | The name of the layer shown to the user when exposed via the tree view UI. |
| `opacity` | `1` | Default opacity of the layer values 0 to 1. |
| `toggleable` | `true` | Allow users to toggle the layer on and off when using the layer tree. |
| `viewer` | `null` | A reference to a Cesium viewer object, if supplied the layer will be added to the map by default, otherwise the layer can be added at a later time. |
| `visible` | `true` | Default visibility of the layer on the map. |
```

### GeoJSON Layer

`import { GeojsonLayer } from "@usace/groundwork-geo"`

**Options**
| Option | Default Value | Description |
| --- | --- | --- |
| `Layer.options` | | All options from the base Layer type above. |
| `options` | `{}` | Options object provided to the lower level Cesium layer object. |
| `options.clampToGround` | `true` | 

**Usage** 
```
const layer = new GeojsonLayer(options)
```

### XYZ Tile Layer

`import { XYZTileLayer } from "@usace/groundwork-geo"`

### Layer Group

Not an actual layer type, but gives you the ability to group layers and manage visibility at the group level, useful for adding layers when using the [[LayerTree]].