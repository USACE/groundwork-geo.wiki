## `tool` LayerTree [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/tools/LayerTree.jsx)

LayerTree is a composite [sidebar tool](https://github.com/USACE/groundwork-geo/wiki/Sidebar#sidebar-tools) that lets users navigate the tree of layers added to the map.

The LayerTree component will automatically get the tree of layers from the layers prop that was provided to the [[Globe]] component.

`import { LayerTree } from @usace/groundwork-geo;`

### Usage

Add the LayerTree to the tools array on a [[Sidebar]] component.
