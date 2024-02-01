## `tool` ZoomPreviousButton [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/tools/ZoomPreviousButton.jsx)

ZoomPreviousButton is a simple tool that can be added to a toolbar. It allows the user to set the camera position to the last stored position.

`import { ZoomPreviousButton } from @usace/groundwork-geo;`

### Props

| Name    | Type   | Default | Description                                               |
| ------- | ------ | ------- | --------------------------------------------------------- |
| `label` | string | `""`    | Text to display next to the icon for the tool if desired. |

### Usage

Add the ZoomPreviousButton as a child to a [[HorizontalToolbar]] component.

```
import { ZoomPreviousButton, HorizontalToolbar, FlexRow } from "@usace/groundwork-geo";

const TopToolbar = () => {
  return (
    <FlexRow bgFilled>
      <HorizontalToolbar>
        <ZoomPreviousButton />
      </HorizontalToolbar>
    </FlexRow>
  );
}
```
