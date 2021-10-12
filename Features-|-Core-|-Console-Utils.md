The console utilities are a set of functions related to printing text for debug or other informational purposes.

Setting global `PRINTTOSCREEN` to true will make these functions output to the screen using `DebugPrint()`.

The console utils expose a shared registry key `game.console` for console output, meant to be used with `util.shared_buffer()` (max set to 128).

## Functions
#### `printcolor(r, g, b, ...)`
Prints varargs in the specified colors.

#### `print(...)`
Overloaded lua print to support UMF, does not override original behavior.

#### `printinfo(...)`
Prints varargs in the info color (0 0.6 1).

#### `warning(msg)`
Prints msg in a warning format and color (1 0.7 0) with stacktrace.

#### `printerror(...)`
Prints varargs in the error color (1 0.2 0).

#### `clearconsole()`
Clears the UMF console buffer.

#### `softassert(s, ...)`
Calls `printerror(...)` if `s` is false, returns all parameters in all cases.
