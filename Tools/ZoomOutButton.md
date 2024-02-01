## `tool` ZoomOutButton [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/tools/ZoomOutButton.jsx)

ZoomOutButton is a simple tool that can be added to a toolbar. It allows the user to zoom the camera out one step. We will likely expose the step size as a prop in the future.

`import { ZoomOutButton } from @usace/groundwork-geo;`

### Props

| Name    | Type   | Default      | Description                                               |
| ------- | ------ | ------------ | --------------------------------------------------------- |
| `label` | string | `"Zoom Out"` | Text to display next to the icon for the tool if desired. |

### Usage

Add the ZoomOutButton as a child to a [[HorizontalToolbar]] component.

```
import { ZoomOutButton, HorizontalToolbar, FlexRow } from "@usace/groundwork-geo";

const TopToolbar = () => {
  return (
    <FlexRow bgFilled>
      <HorizontalToolbar>
      </HorizontalToolbar>
      <HorizontalToolbar justifyContent="end">
        <ZoomOutButton />
      </HorizontalToolbar>
    </FlexRow>
  );
}
```

Note the empty [[HorizontalToolbar]], this allows us to float our ZoomOutButton to the right of the toolbar.
