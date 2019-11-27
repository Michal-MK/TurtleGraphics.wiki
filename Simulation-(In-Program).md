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
- Executes the code.

`Run on fullsize canvas`
- Hides the code input column and executes the code

`Toggle Fullscreen`
- Makes the application render in fullscreen|windowed mode

`Save`
- Saves the code to a file into `./Saves/` dir

`Load`
- Loads code from a file in `./Saves/` dir

`Show/Hide Control Panel`
- Toggles the visibility of all other buttons and controls, extends code input space