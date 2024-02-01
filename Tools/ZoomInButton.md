## `tool` ZoomInButton [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/tools/ZoomInButton.jsx)

ZoomInButton is a simple tool that can be added to a toolbar. It allows the user to zoom the camera in one step. We will likely expose the step size as a prop in the future.

`import { ZoomInButton } from @usace/groundwork-geo;`

### Props

| Name    | Type   | Default     | Description                                               |
| ------- | ------ | ----------- | --------------------------------------------------------- |
| `label` | string | `"Zoom In"` | Text to display next to the icon for the tool if desired. |

### Usage

Add the ZoomInButton as a child to a [[HorizontalToolbar]] component.

```
import { ZoomInButton, HorizontalToolbar, FlexRow } from "@usace/groundwork-geo";

const TopToolbar = () => {
  return (
    <FlexRow bgFilled>
      <HorizontalToolbar>
      </HorizontalToolbar>
      <HorizontalToolbar justifyContent="end">
        <ZoomInButton />
      </HorizontalToolbar>
    </FlexRow>
  );
}
```

Note the empty [[HorizontalToolbar]], this allows us to float our ZoomInButton to the right of the toolbar.
