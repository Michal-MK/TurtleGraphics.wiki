All of the functions are defined in `Turtle` class, simply create an instance of it and call the functions.

> Positioning

`Forward(double pixels);`
- ['pixels' is an integer]
- Moves the turtle in the way it is facing by 'pixels'.

`Rotate(double angle);`
- ['angle' is an integer, units are degrees]
- Rotates the turtle clockwise by given 'angle'.

`Rotate(double angle, bool snap);`
- ['angle' is an integer, units are degrees]
- ['snap' is either "true" or "false"]
- Rotates the turtle to set rotation from its origin rotation if the 'snap' parameter is true,
  otherwise works the same as `Rotate(angle);`.

`MoveTo(double x, double y);`
- ['x' integer pixel coordinate]
- ['y' integer pixel coordinate]
- Teleports turtle to set coordinates.

`DrawTo(double x, double y);`
- ['x' integer pixel coordinate]
- ['y' integer pixel coordinate]
- Teleports turtle to set coordinates and draws direct path to from previous location.

> Drawing

`PenUp();`
- Raises the pen, calls to `Forward(double pixels)` will not draw.

`PenDown();`
- Lowers the pen, calls to `Fowrard(double pixels)` will start drawing.

`SetColor(string colorName);`
- ['colorName' the name of the color or hexadecimal representation prefixed with `#`]
- Sets the brush color to 'colorName'.

`SetColor(byte r, byte g, byte b);`
- ['r','g','b' values from 0-255 representing how much of 'r'ed, 'g'reen, 'b'lue to use]
- Sets the brush color to a color mixed from provided channel values.

`SetColor(byte a, byte r, byte g, byte b);`
- ['a' the value of alpha (transparency) channel 0-255, 0 means fully transparent, 255 means opaque]
- ['r','g','b' values from 0-255 representing how much of 'r'ed, 'g'reen, 'b'lue to use]
- Sets th brush color to a color mixed from provided channel values.

-> SetColor also comes with an `int` and `double` variants

`SetBrushSize(double size);`
- ['size' integer size in pixels]
- Sets the brush width to provided 'size'
!- Setting this value to sizes larger than the monitor resolution will cover all controls, restarting the program is currently the only solution.

`SetLineCapping(PenLineCap value);`
- ['value' can be one of {`Flat`, `Round`, `Square`, `Triangle`}]
- Sets the style of the line's start and end.

> Misc

`StoreTurtlePosition();`
- Stores the position and rotation of the turtle into memory to be restored later.

`RestoreTurtlePosition(bool discard = false);`
- ['discard' values `true` or `false`, wheter or not to keep the data in memory even after restoring, allows re-restore]
- Restores turtle position and rotation from stored data in memory.
!- Calling this when no data exists will crash the application!
