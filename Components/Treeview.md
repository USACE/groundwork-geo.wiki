## `component` Treeview [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/components/treeview/Treeview.jsx)

Treeview is a simple implementation of a tree that can be used to manage layers on the map. The out-of-the-box tree view items are designed around the [[Layer]] and [[LayerGroup]] classes and will call the `.show()` and `.hide()` methods on layers by default when a user clicks the checkbox.

There is definitely opportunity for creating a more complex treeview, this is designed to be a starting point for making something more advanced.

`import { Treeview } from @usace/groundwork-geo;`

#### Props

| Name   | Type   | Default | Description                                                                                                                  |
| ------ | ------ | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `data` | [Node] | `[]`    | Array of Nodes that can include [[Layer]]s, [[LayerGroup]]s, or custom Nodes for your use case. See below for the Node spec. |

### Tree Node

Each Node of the tree is an object that has to have the following attributes:

| Name       | Type             | Description                                                                  |
| ---------- | ---------------- | ---------------------------------------------------------------------------- |
| `id`       | string or number | Unique ID for the node                                                       |
| `name`     | string           | Label for the Node in the tree                                               |
| `children` | [Node]           | (optional) used if you want to show child nodes, i.e. a folder with children |
