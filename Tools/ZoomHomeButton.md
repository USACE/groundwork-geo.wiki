## `tool` ZoomHomeButton [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/tools/ZoomHomeButton.jsx)

ZoomHomeButton is a simple tool that can be added to a toolbar. It allows the user to set the camera position to the initial position when the app started up.

`import { ZoomHomeButton } from @usace/groundwork-geo;`

### Props

| Name    | Type   | Default  | Description                                               |
| ------- | ------ | -------- | --------------------------------------------------------- |
| `label` | string | `"Home"` | Text to display next to the icon for the tool if desired. |

### Usage

Add the ZoomHomeButton as a child to a [[HorizontalToolbar]] component.

```
import { ZoomHomeButton, HorizontalToolbar, FlexRow } from "@usace/groundwork-geo";

const TopToolbar = () => {
  return (
    <FlexRow bgFilled>
      <HorizontalToolbar justifyContent="end">
        <ZoomHomeButton label=""/>
      </HorizontalToolbar>
    </FlexRow>
  );
}
```
