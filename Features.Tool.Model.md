The aim of this page is to teach you how to structure your tool vox file and how to use the editor to "rig" it in such a way that UMF is capable of loading it in-game.

The process involves four main steps:
1. [Preparing your vox model for UMF](#model-preparation).
2. [Creating a prefab with your tool in the in-game editor](#in-game-editor).
3. [Configuring the prefab XML in your code](#setup).
4. [Utilizing the armature](#usage).

## Model preparation

You first need to make your tool model in whatever editor you use. MagicaVoxel is the most common and will be documented here, but any vox editor should work.

Then, separate each moving part into a separate object with a unique name:

[[images/umf-tool-magica]]

**Note:** Every moving part of your tool _must be its own object_ and _can't be duplicated in-game_. Make sure to include as many objects as you need—even if some _look_ identical.

Once you have split your model into component parts, export the vox file into your mod folder. 

## In-Game Editor

The editor is where you'll do most of the fine-tuning on the model, like positioning objects, naming components, and creating bones. This guide will _not_ cover the basics of the editor; [have a look at the official documentation for that](https://www.teardowngame.com/modding/index.html#editor).

**Note:** To get your files in the editor, you must press "edit" on an existing _content mod_ (e.g. `basic.xml`). Then _copy_, don't _move_, your vox into that folder. You can now access your model through a new _vox object_.

Select your model using the "file" property of the vox object, but make sure the "object" property is set to "\<root\>"

Next, split your model into its subshapes using `Tools > Split up vox to subshapes`. If you formatted your model correctly in [the previous section](#model-preparation), this should create a bunch of vox objects in the editor.

**Note:** Since Teardown uses 0.5 scale for tool voxels, it's a good idea to set the "scale" property in your vox objects to 0.5, as this simplifies things a little later. 

[[images/umf-tool-editor-1]]

Once that's done you can split the vox its component shapes and put them in a new group, this group will be the prefab we export later.

[[images/umf-tool-editor-2]]
[[images/umf-tool-editor-3]]
*Note: at this point you should move the center of the main group to where you want the "center of mass" to be.*

With the basic setup out of the way, it's time to start organizing this thing...

[[images/umf-tool-editor-4]]

Alright so there's a few important things to understand here for this structure to make sense:
### Groups
Groups *with a name* in the editor will be interpreted as "bones" by UMF, this means that you'll be able to move and rotate them local to their parent with code much like you're able to in the editor. This also means that if you move one of the parent groups, all its children will move with it in the way you would expect.

The center of rotation for these bones is defined by where you place the center of the group. The default position and orientation of your bone will be `Transform(Vec(0, 0, 0), QuatEuler(0, 0, 0))`, setting the transform of the bone is relative to the position you setup in the editor.

[[images/umf-tool-editor-5]]

### Vox
Vox elements will move with their parent group and will always keep the same "local position" relative to them. If you've ever tried to rotate a shape around a point you'll find this solves that problem fairly neatly.

### Locations
Locations behave essentially the same as groups in the sense that they're also interpreted as bones, the key difference being that setting their transform in code does not start at `Transform(Vec(0, 0, 0), QuatEuler(0, 0, 0))` but rather at the actual local position relative to their parent.

In general this difference doesn't matter since they're typically used as "markers" that you can reference in code to get a world transform for effects.

[[images/umf-tool-editor-6]]

Finally you can turn the top group into a prefab. In the next step we'll be importing the text content of the generated xml file.

[[images/umf-tool-editor-7]]

## Setup

Importing the prefab in the tool code is fairly simple, we're only going to replace this line in the tool code..:

```lua
TOOL.model = "MOD/vox/physgun.vox"
```

.. to something like this:

```lua
TOOL.model = {
	-- Paste the XML inside the [[ ]]
	prefab = [[
		<prefab version="0.9.2">
			<group id_="347689696" open_="true" name="physgun" pos="-21.875 0.825 6.15" rot="0.0 180.0 0.0">
				... A bunch of XML ...
			</group>
		</prefab>
	]],
	objects = {
		{ "cannon", Vec( 5, 3, 5 ) },
		{ "core_2", Vec( 5, 2, 5 ) },
		{ "core_1", Vec( 5, 2, 5 ) },
		{ "core_0", Vec( 5, 2, 5 ) },
		{ "arm_21", Vec( 1, 1, 2 ) },
		{ "arm_11", Vec( 1, 1, 2 ) },
		{ "arm_01", Vec( 1, 1, 2 ) },
		{ "arm_20", Vec( 1, 1, 5 ) },
		{ "arm_10", Vec( 1, 1, 5 ) },
		{ "arm_00", Vec( 1, 1, 5 ) },
		{ "body", Vec( 9, 6, 5 ) },
	},
}
```

Here are the values that can go in the model table:

### `prefab` (required)

The entire text content of the prefab XML you exported in the previous step as a string. The actual indentation inside the string does not matter and there's a few ignored properties that you may remove if you wish to trim down the size of the prefab.

### `objects` (required)

This is the list of objects as seen in the Outline in MagicaVoxel:

[[images/umf-tool-setup-1]]

For each object in that list, you need a corresponding entry in the objects table with the format:
```lua
{ "name", Vec( x, y, z ) }
```
The Vector on each line is the size *as seen in MagicaVoxel in edit mode*:

[[images/umf-tool-setup-2]]

### `scale` (optional)

If you did not rig the model with the proper (0.5) scale in the editor, you can set this property to 0.5.

### `path` (optional)

If for some reason the path to the vox file is wrong in your prefab, you can override it with this property.

---

And that's it! Please be aware that the position of the tool on your screen is not dependant on where it is in Magica unlike basic tool models. To position it properly you have to use [`SetToolTransform`](https://teardowngame.com/modding/api.html#SetToolTransform) with a transform relative to the camera (such as `Transform( Vec( 0.425, -0.375, -0.55 ), QuatEuler( 0, 0, 0 ) )`)

## Usage

There are two main aspects of this new tool armature that are particularly useful at run-time:
- Manipulating the bones, i.e. changing their position and/or rotation.
- Querying the transforms of the bones in the world.

### Bone Manipulation

All bone manipulation should be done in the tool's Animate callback, this event is called right before UMF updates the tool armature and applies it to the tool model.

```lua
function TOOL:Animate()
	local armature = self.armature

	-- slowly rotate the arms_rot bone along its Z axis (roll)
	armature:SetBoneTransform( "arms_rot", Transform( Vec(), QuatEuler( 0, 0, GetTime() * 60 ) ) )
end
```

Currently you can only change the local transform of the bone and its jiggle parameters:
```lua
-- Set "offset" transform of the bone, moving it relative to its starting position.
armature:SetBoneTransform( "bone_name", Transform( ... ) )
-- Change the jiggle behavior: amount and optional constraints such as gravity, by default there is no jiggle.
armature:SetBoneJiggle( "bone_name", amount, { gravity = 1 } )
```

### Bone Querying

A common need when making tools is getting a position on the tool to draw something like a sprite, a line, spawn particles, etc.
The tool table provides a shorthand to get the position in the world of a specific bone:

```lua
local transform = self:GetBoneGlobalTransform( "bone_name" )
```

It bears repeating that this is a *world* transform, meaning you don't have to do any more conversion on it to use it in drawing and particles functions.

Another shorthand function related to the armature is the debug draw function to call in your tick or draw callback:
```lua
self:DrawDebug()
```

[[images/umf-tool-usage-1]]

***Tip**: You can combine this with `TOOL:DrawInWorld( transform )` for a full debug view of your tool.*

## Next steps

That's it for this tutorial on UMF Tool Armatures, one significantly annoying part of this system is having to manually animate each bone yourself. [[I'm working on that|Features.Tool.Animation]].