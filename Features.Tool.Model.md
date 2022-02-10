The aim of this page is to teach you how to structure your tool vox file and how to use the editor to "rig" it in such a way that UMF is capable of loading it in-game.

It is segmented in four main steps:
1. [Making sure your vox model will work with the system](#magicavoxel).
2. [Using the Teardown Editor to create your prefab](#in-game-editor).
3. [Setting up the prefab with your tool](#setup).
4. [Using the armature](#usage).

## MagicaVoxel

You're going to need to make your tool model in whatever editor you use, I use MagicaVoxel but you're free to use anything you want if you can get it to output .vox files.

You have to then separate each moving part into its own object and give each of these objects a unique name like so:

[[images/umf-tool-magica]]

One of the most important things to remember when making your tool is that UMF is not magic. Every moving part of your tool must be its own object and can't be duplicated in-game so make sure to include as many objects as you need - even if some *look* identical.

## In-Game Editor

The editor is where you'll do most of the fine-tuning on the model; positioning shapes, creating bones, etc...

[[images/umf-tool-editor-1]]
[[images/umf-tool-editor-2]]
[[images/umf-tool-editor-3]]
[[images/umf-tool-editor-4]]
[[images/umf-tool-editor-5]]
[[images/umf-tool-editor-6]]
[[images/umf-tool-editor-7]]

## Setup
## Usage