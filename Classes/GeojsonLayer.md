## `class` GeojsonLayer extends [[Layer]]

`import { GeojsonLayer } from "@usace/groundwork-geo";`

**new GeojsonLayer(options)**

| Name                    | Type    | Default | Description                                                     |
| ----------------------- | ------- | ------- | --------------------------------------------------------------- |
| `...Layer.options`      |         |         | All options from the base Layer type above.                     |
| `options`               | object  | `{}`    | Options object provided to the lower level Cesium layer object. |
| `options.clampToGround` | boolean | `true`  | Make the GeoJSON geometry follow the terrain                    |

#### Methods

Currently there are no public methods on `GeojsonLayer`
