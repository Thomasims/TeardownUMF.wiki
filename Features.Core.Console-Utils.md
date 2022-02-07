The console utilities are a set of functions related to printing text for debug or other informational purposes.

Setting global `PRINTTOSCREEN` to true will make these functions output to the screen using `DebugPrint()`.

The console utils expose a shared registry key `game.console` for console output, meant to be used with `util.shared_buffer()` (max set to 128).

## Functions
### `printcolor (r, g, b)`
Prints its arguments in the specified color to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
#### Parameters:
- `r`: number
- `g`: number
- `b`: number

### `print (...)`
Prints its arguments to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
#### Parameters:
- `...`: any

### `printinfo (...)`
Prints its arguments to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
#### Parameters:
- `...`: any

### `warning (msg)`
Prints a warning and the current stacktrace to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
#### Parameters:
- `msg`: any

### `printerror (...)`
Prints its arguments to the console.
 Also prints to the screen if global `PRINTTOSCREEN` is set to true.
#### Parameters:
- `...`: any

### `clearconsole ()`
Clears the UMF console buffer.

### `softassert (b)`
To be used with `pcall`, checks success value and prints the error if necessary.
#### Parameters:
- `b`: boolean
#### Returns:
- any