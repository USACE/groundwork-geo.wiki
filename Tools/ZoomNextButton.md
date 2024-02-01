## `tool` ZoomNextButton [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/tools/ZoomNextButton.jsx)

ZoomNextButton is a simple tool that can be added to a toolbar. It allows the user to go to the last position that was stored by clicking the [[ZoomPreviousButton]].

`import { ZoomNextButton } from @usace/groundwork-geo;`

### Props

| Name    | Type   | Default | Description                                               |
| ------- | ------ | ------- | --------------------------------------------------------- |
| `label` | string | `""`    | Text to display next to the icon for the tool if desired. |

### Usage

Add the ZoomNextButton as a child to a [[HorizontalToolbar]] component.

```
import { ZoomNextButton, HorizontalToolbar, FlexRow } from "@usace/groundwork-geo";

const TopToolbar = () => {
  return (
    <FlexRow bgFilled>
      <HorizontalToolbar>
        <ZoomNextButton />
      </HorizontalToolbar>
    </FlexRow>
  );
}
```
