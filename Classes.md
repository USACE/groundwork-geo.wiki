## Layers

These classes provide some useful ways to create and manage layers on the map with a more uniform API than the native Cesium objects.

### Layer

`import { Layer } from "@usace/groundwork-geo"`

Layer is the base class used for all layer types, not typically used outside of internal use, but if you need to create a custom layer type you can import it and extend it.


***


### GeoJSON Layer

`import { GeojsonLayer } from "@usace/groundwork-geo"`

**Usage** 
```
const layer = new GeojsonLayer(options)
```

### XYZ Tile Layer

`import { XYZTileLayer } from "@usace/groundwork-geo"`

### Layer Group

Not an actual layer type, but gives you the ability to group layers and manage visibility at the group level, useful for adding layers when using the [[LayerTree]].