The hook system is the event backbone of UMF, it catches base-game events such as `tick()` and `init()` and provides a generalized interface to built-in and custom events.
[A list of built-in events can be found below.](#built-in-events)

We can attach code to an event by attaching to it a function we will call "handler", like so:
```lua
hook.add("base.update", function(dt)
    -- This code is called when update() is called.
end)
```
If you wish to remove a handler later, you need to also give it an identifier:
```lua
hook.add("base.tick", "my_handler", function()
    DebugPrint("This is running once in tick()")
    -- For this example, we remove the handler here so it doesn't run again in subsequent ticks
    hook.remove("base.tick", "my_handler")
end)
```
To run custom events, you can either use `hook.run` or `hook.saferun`, the latter will not propagate errors but rather log them.
```lua
hook.add("my_event", function(a, b, c)
    DebugPrint("my event called with parameters " .. a .. ", " .. b .. ", and " .. c)
end)
hook.run("my_event", "param 1", "param 2", "param 3")
```

## Functions
### `hook.add (event, identifier, func)`
Hooks a function to the specified event.
- Parameters:
  - `event` (string): Event name.
  - `identifier` (any, optional): Unique identifier for this function.
  - `func` (function): Function to call when the event is triggered.

### `hook.remove (event, identifier)`
Removes a hook to an event by its identifier.
- Parameters:
  - `event` (string): Event name.
  - `identifier` (any): Unique identifier of the function to remove.

### `... = hook.run (event, ...)`
Executes all hooks associated to an event.
- Parameters:
  - `event` (string): Event name.
  - `...` (any): Parameters to pass along.
- Returns:
  - `...` (any): Return values of the first handler that returned something.

### `... = hook.saferun (event, ...)`
Executes all hooks associated to an event with `pcall`.
- Parameters:
  - `event` (string): Event name.
  - `...` (any): Parameters to pass along.
- Returns:
  - `...` (any): Return values of the first handler that returned something.

### `used = hook.used (event)`
Tests if an event has hooks attached.
- Parameters:
  - `event` (string): Event name.
- Returns:
  - `used` (boolean): True if the event has handlers.

## Additional Helpers

### `result = shoulddraw (kind)`
Tests if a UI element should be drawn by calling the event `api.shoulddraw`.
- Parameters:
  - `kind` (string): Part of the UI to test for.
- Returns:
  - `result` (boolean): True if no handler returned `true`.

### `UpdateQuickloadPatch ()`
Updates the list of libraries known by the Quickload Patch.

### `invehicle = IsPlayerInVehicle ()`
Checks if the player is in a vehicle.
- Returns:
  - `invehicle` (boolean): True if the player is in a vehicle

## Built-in Events
- `base.init`
  - Called with `init()`
- `base.tick`
  - Parameter: `dt` (number) Delta time
  - Called with `tick()`
- `base.update`
  - Parameter: `dt` (number) Delta time
  - Called with `update()`
- `base.predraw`
  - Parameter: `dt` (number) Delta time
  - Called before `draw()`
- `base.draw`
  - Parameter: `dt` (number) Delta time
  - Called after `draw()`
- `base.command.*` (replace * by a game command)
  - Parameter: `...` Parameters received
  - Called with `handleCommand()`
- `base.precmd`
  - Parameter: `cmd` (string) Command being called
  - Parameter: `args` (table) packed list of arguments
  - Called before `Command()`
- `base.postcmd`
  - Parameter: `cmd` (string) Command being called
  - Parameter: `args` (table) packed list of arguments
  - Parameter: `res` (table) packed list of results
  - Called after `Command()`
- `api.firsttick`
  - Called once on the first tick
- `api.mouse.pressed`
  - Parameter: `button` (string) Mouse button
- `api.mouse.released`
  - Parameter: `button` (string) Mouse button
- `api.mouse.wheel`
  - Parameter: `wheel` (number) Scroll amount
- `api.mouse.move`
  - Parameter: `dx` (number) X Delta movement
  - Parameter: `dy` (number) Y Delta movement
- `api.key.pressed`
  - Parameter: `key` (string) Key name
- `api.key.released`
  - Parameter: `key` (string) Key name
- `api.player.enter_vehicle`
  - Parameter: `vehicle` (number) Vehicle handle
- `api.player.exit_vehicle`
- `api.player.switch_tool`
  - Parameter: `new_tool` (string) New tool ID
  - Parameter: `old_tool` (string) Old tool ID
- `api.newmeta`
  - Parameter: `name` (string) Metatable name
  - Parameter: `meta` (table) Metatable