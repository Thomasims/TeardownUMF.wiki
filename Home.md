The UMF is split into a number of categories, files within these categories can be independent or require other files.

### Core
The core contains the [[Hook System|Features.Core.Hook-System]]
 and [[Console utilities|Features.Core.Console-Utils]]
 used throughout the rest of the framework.

### Tools
The Tool System is designed to make the process of writing custom tools much easier.
- [[Overview|Features.Tool.Overview]]
- [[Rigging a Model|Features.Tool.Model]]
- [[Animating the Model|Features.Tool.Animation]] (WIP)

### Vector Math
These helpers facilitate writing more-concise code when dealing with [[Vectors|Features.Vector-Math.Vector]], [[Quaternions|Features.Vector-Math.Quaternion]] and [[Transformss|Features.Vector-Math.Transform]].

### Entities
The entity system wraps the game's entity handles with an object to allow Object-Oriented Programming when dealing with the game world.
- [[Entity|Features.Entities.Entity]] - Base entity, every other entity inherits from this.
- [[Body|Features.Entities.Body]] - Body class.
- [[Shape|Features.Entities.Shape]] - Shape class.
- [[Joint|Features.Entities.Joint]] - Joint class.
- [[Light|Features.Entities.Light]] - Light class.
- [[Location|Features.Entities.Location]] - Location class.
- [[Screen|Features.Entities.Screen]] - Screen class.
- [[Trigger|Features.Entities.Body]] - Trigger class.
- [[Vehicle|Features.Entities.Body]] - Vehicle class.
- [[Player|Features.Entities.Player]] - Player class. This class does not inherit from Entity since the player does not have a handle.

### Utilities
This category keeps the various helpers used around the framework that don't really fit anywhere else. 
- [[Registry|Features.Utils.Registry]] - Registry tools to facilitate real-time communication between scripts.
- [[Visual|Features.Utils.Visual]] - Frequently used drawing functions.
- [[Meta|Features.Utils.Meta]] - OOP helpers.
- [[XML|Features.Utils.XML]] - XML Encoding & Decoding.
- [[Debug|Features.Utils.Debug]] - Stacktrace-related functions.
- [[Detouring|Features.Utils.Detouring]] - Global detouring helpers.
- [[Timer|Features.Utils.Timer]] - Provides an easy way to execute code at a set time. *! TIMERS ARE ERASED ON QUICKLOAD !*

### Animation
This category contains the systems related to animation and armatures.
- [[Armatures|Features.Animation.Armature]] - System for defining and manipulating bone hierarchies.
- [[State Graph|Features.Animation.State-Graph]] - Animation State & Transition (WIP)
- [[Anim Graph|Features.Animation.Anim-Graph]] - Animation Data (WIP)

### TDUI
The aim of TDUI is to simplify UI design through the use of reusable components.
The code is still unstable and thus prone to change.
- [[Overview|Features.TDUI.Overview]]