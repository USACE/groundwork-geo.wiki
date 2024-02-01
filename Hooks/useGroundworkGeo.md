## `hook` useGroundworkGeo [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/hooks/useGroundworkGeo.jsx)

useGroundworkGeo gives you access to some of the state and methods managed inside the GroundworkGeo internal store. There are a couple of ways to get access to the lower-level Cesium.Viewer object, this is one.

At this point the hook must be used by a component rendered beneith a MapLayout wrapper to get access to the internal store. We are working on making it so you can access the information from any component in your app through the hook.

`import { useGroundworkGeo } from @usace/groundwork-geo;`

The hook returns an object with the following keys:

| Name      | Description                        |
| --------- | ---------------------------------- |
| `viewer`  | access to the Cesium.Viewer object |
| `flyTo`   | fly to a [[Position]]              |
| `zoomIn`  | zoom in by one step                |
| `zoomOut` | zoom out by one step               |

#### Usage Example

```
  const MyComp = () => {
    const { zoomIn } = useGroundworkGeo();

    return <button onClick={zoomIn}></button>
  }
```
