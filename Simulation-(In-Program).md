## Inputs

> Text input:

`BackgroundColor`
- [Accepts a plaintext color name or hexadecimal value prefixed with `#`]
- Sets the background color of the canvas to provided value


> CheckBox input:

`ShowTurtle`
- Show/hide turtle on the canvas

`Animate Path`
- Turtle draws each segment slowly to see the motion, otherwise one operation is performed instantly

> Slider input:

`Animate Path Speed`
- [1-50], DEFAULT=1
- How many steps to render between finishing one segment

`Turtle Speed`
- [1-50], DEFAULT=1
- How many UI updates to skip while calculating the path
Eg. `Turtle Speed = 5` -> Calculate 5 path segments -> Display them -> Repeat


## Buttons
`Run (F5)`

`Run on fullsize canvas`

`Toggle Fullscreen`

`Save`

`Load`

`Show/Hide Control Panel`