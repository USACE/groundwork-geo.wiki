## `component` Sidebar [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/components/Sidebar.jsx)

Sidebar manages the activity bar (set of buttons/tab things) and any active panels on the left side of the map.

The Sidebar component can be used to compose your own set of tools to render, you can provide a list of tools to the `tools` prop and the Sidebar handles active states etc...

Each Sidebar tool must meet a certain format, see the tools section below for more detail.

`import { Sidebar } from @usace/groundwork-geo;`

#### Props

| Name    | Type     | Default | Description                                 |
| ------- | -------- | ------- | ------------------------------------------- |
| `tools` | [object] | `[]`    | Array of tools to render using the sidebar. |

### Sidebar Tools

Sidebar tools are a composite of two React.Components and an identifier. The sidebar is meant to manage tools that have a more complex interaction pattern than a simple button can handle or that can fit in a toolbar. Typically these will be a button with an icon and a panel with the UI content.

Sidebar tools must be objects with the following structure:

```
const sidebarTool = {
  id: <string>,
  Button: <component>,
  Panel: <component>
}
```

For example, the LayerTree tool source looks like this:

```
import { SidebarButton, Panel, Treeview } from "@usace/groundwork-geo";
import { VscLayers } from "react-icons/vsc";
import { useConnect } from "redux-bundler-hook";

const LayerTreeButton = ({ ...props }) => {
  return (
    <SidebarButton {...props}>
      <VscLayers size={32} />
    </SidebarButton>
  );
};

const LayerTreePanel = ({ children, ...props }) => {
  const { layers } = useConnect("selectLayers");
  return (
    <Panel {...props}>
      <Treeview data={layers} />
    </Panel>
  );
};

const LayerTree = {
  id: "layer-tree",
  Button: LayerTreeButton,
  Panel: LayerTreePanel,
};

export { LayerTreeButton, LayerTreePanel, LayerTree };
export default LayerTree;
```

The [[SidebarButton]] should contain an icon with a size of 32 pixels, this can be adjusted, but each sidebar button should have the same size set. The [React Icons](https://react-icons.github.io/react-icons/) library is a great source of icons from many sources, and we are maintaining a map-specific icon libarary as part of the corpsmap team on NPM at `@corpsmap/map-icons-react`.
