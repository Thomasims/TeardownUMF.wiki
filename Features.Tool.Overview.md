The tool system in UMF is designed to simplify the tool-creation process in Teardown by replacing the boilerplate code with subjectively more-readable (boilerplate) code.

A (very) simple tool in vanilla Teardown would look like this:
```lua
function init()
	-- Register the tool and activate
	RegisterTool("my_tool", "My Tool", "MOD/tool_model.vox")
	SetBool("game.tool.my_tool.enabled", true)
end

function tick()
	-- tick() is called all the time, so we need to make sure the tool is actually active
	if GetString("game.player.tool") == "my_tool" then
		local player_transform = GetPlayerCameraTransform()
		-- This check makes sure the left mouse button was just pressed this frame
		if InputPressed("lmb") then
			-- Create an explosion on the player
			Explosion(player_transform.pos, 2)
		end
		-- Put a red light on the player when the tool is active
		PointLight(player_transform.pos, 1, 0, 0)
	end
end
```

The same functionality with UMF would look like this:
```lua
#include "umf.lua"

-- Make sure this is local, this table will get all the "stuff" that goes in your tool
local TOOL = {}

-- The model and visible name are declared as properties instead of simple parameters
TOOL.model = "MOD/tool_model.vox"
TOOL.printname = "My Tool"

function TOOL:Tick()
	-- TOOL:Tick() is ONLY called when the tool is active
	local player_transform = GetPlayerCameraTransform()
	PointLight(player_transform.pos, 1, 0, 0)
end

function TOOL:LeftClick()
	-- This function is called once each time you press the left mouse button
	-- TOOL:LeftClick() is ONLY called when the tool is active
	local player_transform = GetPlayerCameraTransform()
	Explosion(player_transform.pos, 2)
end

-- Don't forget to actually register the tool with RegisterToolUMF to let UMF know it should
-- call RegisterTool internally and start handling events for it
RegisterToolUMF("my_tool", TOOL)
```

This is the basic format that the rest of the system adheres to, as you might have guessed `Tick` and `LeftClick` aren't the only two things you can write after `TOOL`. [A list of all these events can be found below.](#events)

The tool system integrates support for the [[armature system|Features.Animation.Armature]] through a special definition of `TOOL.model`:

```lua
TOOL.model = {
	prefab = [[<prefab version="0.9.2"> ... </prefab>]],
	objects = {
		{ "object1", Vec( 5, 3, 5 ) },
		{ "object2", Vec( 9, 6, 5 ) },
		...
	},
}
```
[[You can find more info on setting the model and rigging it here|Features.Tool.Model]].

## Functions

### `TOOL = RegisterToolUMF (id, TOOL)`
Registers a tool using UMF.
- Parameters:
  - `id` (string): Identifier of the tool, see [`RegisterTool`](https://teardowngame.com/modding/api.html#RegisterTool).
  - `TOOL` (table): See [TOOL Table](#tool-table).
- Returns:
  - `TOOL` (table): Passthrough parameter.

### `TOOL:DrawInWorld (transform)`
Draws the tool in the world instead of the player view.
- Parameters:
  - `transform` (Transform, optional): World-space transform to use as the tool position.

### `transform = TOOL:GetTransform ()`
Gets the transform of the tool.
- Returns:
  - `transform` ([[Transform|Features.Vector-Math.Transform]]): Tool World-space Transform.

### `transform = TOOL:GetPredictedTransform ()`
Gets the predicted transform of the tool.
This function essentially aims to negate the frame delay between the tool and anything you want to draw in the world using its transform. This is a fundamental limitation of the game API and cannot be perfectly avoided.
- Returns:
  - `transform` ([[Transform|Features.Vector-Math.Transform]]): Tool World-space predicted Transform.

### `transform = TOOL:GetTransformDelta ()`
Gets the transform delta of the tool.
- Returns:
  - `transform` ([[Transform|Features.Vector-Math.Transform]]): Tool World-space Transform difference since last frame.

### `transform = TOOL:GetBoneGlobalTransform (bone, nopredicted)`
Gets the transform of a bone on the tool in world-space.
*The tool **MUST** have a rigged model to use this!*
- Parameters:
  - `bone` (string): Identifier of the bone on the armature.
  - `nopredicted` (boolean, optional): Don't use the predicted transform.
- Returns:
  - `transform` ([[Transform|Features.Vector-Math.Transform]]): Bone World-space Transform.

### `TOOL:DrawDebug (nobones, nobounds, nopredicted)`
Draws the debug armature of the tool.
*The tool **MUST** have a rigged model to use this!*
- Parameters:
  - `nobones` (boolean, optional): Don't draw bones.
  - `nobounds` (boolean, optional): Don't draw bounds.
  - `nopredicted` (boolean, optional): Don't use the predicted transform.

## Events

### `TOOL:Initialize ()`
This event is called on the first tick

### `TOOL:Animate (body, shapes)`
This event is called before TOOL:Tick() and before the armature is updated (if you have one.)
- Parameters:
  - `body` (Body): Tool body.
  - `shapes` (Shape[]): List of shapes inside the Tool body.

### `TOOL:Tick (dt)`
This event is called during tick() if the tool is deployed.
- Parameters:
  - `dt` (number): Delta time since last frame.

### `TOOL:Update (dt)`
This event is called during update() if the tool is deployed.
- Parameters:
  - `dt` (number): Delta time since last frame (always 0.01666).

### `TOOL:Draw (dt)`
This event is called during draw() if the tool is deployed.
- Parameters:
  - `dt` (number): Delta time since last frame.

### `TOOL:ShouldLockMouseWheel ()`
This event is called every frame, returning `true` here will prevent the mousewheel from switching to another tool.

### `TOOL:Deploy ()`
This event is called when the tool gets deployed.

### `TOOL:Holster ()`
This event is called when the tool gets holstered.

### `TOOL:MouseWheel (ds)`
This event is called when the mouse wheel is scrolled with the tool deployed and useable.
*Note that this will only work if you're also returning true in `TOOL:ShouldLockMouseWheel()`*
- Parameters:
  - `ds` (number): Movement of the mouse wheel.

### `TOOL:MousePressed (button)`
This event is called when the player presses a mouse button with the tool deployed and useable.
- Parameters:
  - `button` (string): Button name.

### `TOOL:MouseReleased (button)`
This event is called when the player releases a mouse button with the tool deployed and useable.
- Parameters:
  - `button` (string): Button name.

### `TOOL:LeftClick ()`
This event is called when the player presses the left mouse button with the tool deployed and useable.

### `TOOL:LeftClickReleased ()`
This event is called when the player releases the left mouse button with the tool deployed and useable.

### `TOOL:RightClick ()`
This event is called when the player presses the right mouse button with the tool deployed and useable.

### `TOOL:RightClickReleased ()`
This event is called when the player releases the right mouse button with the tool deployed and useable.

## TOOL Table

Here is structure of the tool table that UMF understands. You can add your own keys and use them in your code, they will simply be ignored by the system.

*The following properties must be set before calling `RegisterToolUMF`:*
- `printname` (string): Name displayed on the screen when the tool is deployed.
- `model` (string or table): Model path or complex model definition:
	- `prefab` (string): Text content of a prefab (.xml) file defining the model parts and armature bones. [[More info|Features.Tool.Model]].
	- `objects` (table): List of objects as seen in magica. [[More info|Features.Tool.Model]].
	- `path` (string, optional): Override vox file to use for the tool, otherwise it will be extracted from `prefab`.
	- `scale` (number, optional): Override scale of the tool armature.
- `group` (number, optional): Group of the tool, see [`RegisterTool`](https://teardowngame.com/modding/api.html#RegisterTool).

*The following properties can be changed at any time:*
- `ammo` (number or string, optional): Ammo displayed on the screen when the tool is deployed.
- `enabled` (boolean, optional): shortcut for `Set/GetBool("game.tool.<id>.enabled")`.

*The following properties **CANNOT** be changed:*
- `armature` ([[armature|Features.Animation.Armature]], readonly): Armature used to manipulate the tool model.
- `id` (string, readonly): Identifier set in `RegisterToolUMF`.