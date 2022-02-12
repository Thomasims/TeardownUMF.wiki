The console utilities are a set of functions related to printing text for debug or other informational purposes.

Setting global `PRINTTOSCREEN` to true will make these functions output to the screen using `DebugPrint()`.

The console utils expose a shared registry key `game.console` for console output, meant to be used with `util.shared_buffer()` (max set to 128).

## Functions
### `printcolor (r, g, b, ...)`
Prints its arguments in the specified color to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
- Parameters:
  - `r` (number): Red (0-1).
  - `g` (number): Green (0-1).
  - `b` (number): Blue (0-1).
  - `...` (any): Things to print out.

### `print (...)`
Prints its arguments to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
- Parameters:
  - `...` (any): Things to print out.

### `printinfo (...)`
Prints its arguments to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
- Parameters:
  - `...` (any): Things to print out.

### `warning (msg)`
Prints a warning and the current stacktrace to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
- Parameters:
  - `msg` (any): Message to print out.

### `printerror (...)`
Prints its arguments to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
- Parameters:
  - `...` (any): Things to print out.

### `clearconsole ()`
Clears the UMF console buffer.

### `b, msg, ... = softassert (b, msg, ...)`
To be used with `pcall`, checks success value and prints the error if necessary.
- Parameters:
  - `b` (any): Check value (falsy values will print a warning).
  - `msg` (any): Message for the warning or rest of the varargs.
  - `...` (any): varargs.
- Returns:
  - `b` (any): Passthrough parameter.
  - `msg` (any): Passthrough parameter.
  - `...` (any): Passthrough parameter.