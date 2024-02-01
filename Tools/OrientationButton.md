## `tool` OrientationButton [</>](https://github.com/USACE/groundwork-geo/blob/main/lib/tools/OrientationButton.jsx)

OrientationButton is a simple tool that can be added to a toolbar. It allows the user to set the camera position to nadir with north up, handy if you've been spinning the globe around and are somehow upside down.

`import { OrientationButton } from @usace/groundwork-geo;`

### Props

| Name    | Type   | Default | Description                                               |
| ------- | ------ | ------- | --------------------------------------------------------- |
| `label` | string | `""`    | Text to display next to the icon for the tool if desired. |

### Usage

Add the OrientationButton as a child to a [[HorizontalToolbar]] component.

```
import { OrientationButton, HorizontalToolbar, FlexRow } from "@usace/groundwork-geo";

const TopToolbar = () => {
  return (
    <FlexRow bgFilled>
      <HorizontalToolbar>
      </HorizontalToolbar>
      <HorizontalToolbar justifyContent="end">
        <OrientationButton />
      </HorizontalToolbar>
    </FlexRow>
  );
}
```

Note the empty [[HorizontalToolbar]], this allows us to float our OrientationButton to the right of the toolbar.
