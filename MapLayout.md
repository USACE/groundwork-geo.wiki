#### Import 
`import { MapLayout } from "@usace/groundwork-geo"`

The `MapLayout` component wraps the Cesium globe and provides the ability to add toolbars and sidebars via props.  This means you can write custom tools and add them to the toolbar alongside the out of the box tools that come with Groundwork-Geo. Now, you don't _have to_ add tools to these locations, you can build your UI however you like, it just means you can.

#### Props
| Prop | Default Value | Description |
| --- | --- | --- |
| `topToolbar` | `null` | A React component that will sit above the map, typically you would use the [[HorizontalToolbar]] as the base for a custom toolbar |

#### Example