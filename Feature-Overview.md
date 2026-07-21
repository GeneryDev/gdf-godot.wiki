Below is a list of major features in gdf-godot. Note that not all need to be used in any one project; some are strongly recommended, and others on a need-to-use basis. For each entry, there's a recommendation for when to use it, and if applicable, a vanilla Godot counterpart it is meant to replace.


1. GdfAnimationTree: Serves as an AnimationTree with extra features for more complex use cases (such as player characters). This is optional though; unless you're going to use the extra features, prefer the vanilla version.

    a. Provides a way to attach "event name" strings to animation nodes (state machine states, OneShot, etc.). Then you can call TriggerEvent on the animation tree to automatically trigger animation nodes with that event name (i.e. transition to that particular state, or fire a OneShot animation, etc.).
    This is in contrast to the "vanilla" way of triggering those nodes, by setting properties with long names tied to the path from the tree root to the animation node.

    b. Provides a way to attach "expressions" to animation nodes (Add, BlendSpace2D, etc.). These expressions get evaluated every frame, and their result gets written to the property corresponding to the node.
    This is in contrast to the "vanilla" way of setting tunable values for animation nodes, by setting properties with long names tied to the path from the tree root to the animation node.

2. GdfAudioPlayer: General-purpose audio player node with lots of useful properties and features. It's recommended to use GdfAudioPlayer whenever possible.

    a. Deduplication. Makes audio players avoid playing the same sound multiple times in a short period of time (even across different GdfAudioPlayer instances).

    b. Global audio pooling. Allows a sound to finish playing (or fade out) after the object it's attached to is removed from the tree.

    c. Mute-able. If a node is added to the "muted" group, all GdfAudioPlayers that are children of that node (directly or indirectly) will be muted.

    d. Finished signal

3. Composition: Still figuring this one out. But generally GetChildOfType<T>() or GetComponent<T>() are easier-to-use alternatives to "Unique Name in Owner".
4. [Data Framework](Data-Framework): Exposes data structures for use anywhere in the scene tree. Strongly recommended for any game UI.
5. DebugCommandSystem: Provides the ability to define debug commands to use during development, a console to input commands in-game, and a macro system to bind commands to key combinations.
6. GdfInputSystem: Provides an alternative way to set up inputs for your project, organized by the in-game context in which they are used. Admittedly, setup is a bit tedious at the moment, but it's recommended if you want any of these features.

    a. Input buffering is built-in out of the box.

    b. Supports automatic input method switching

    c. Input remapping is supported

    d. For local multiplayer, supports multiple players on different parts of the keyboard, on different controllers, or a mixture of keyboard and controller.

    e. Input icons (soon?)

7. ResourceReference: A resource that holds a path/uid to a resource, without necessarily preloading it. Also allows you to load the resource, either immediately or asynchronously. Consider using this instead of PackedScene in exported variables if you don't want the scene to be preloaded onto memory.
8. SignalStation: Provides a way to connect signals across scenes without the need to create a dedicated script on the scene's root node with signals/methods to communicate up and down. Use as needed.
9. ValueSource: Family of resources used to dynamically compute a value. Use as needed.
10. MethodCaller: Node designed to provide a user-friendly interface to connect a method call in the editor. Includes extra features, such as dynamically computed method arguments, and the ability to replicate calls through RPCs. Use as needed.
11. [Room](Networking-(P2P)-Framework#room): Provides a programming interface for multiplayer support (online or local). Use if the game uses multiplayer in any capacity.
12. [GdfRpcSystem](Networking-(P2P)-Framework#gdfrpc): Provides an alternative way of sending RPCs. Recommended if the game uses online multiplayer.
13. PhysicsQuerySystem: Provides a faster and more memory-efficient way of performing physics queries (faster than DirectSpaceState3D access) (WIP, currently only 3D raycasts)
14. PropertyStack: Provides a light way of creating properties that can be modified by multiple sources simultaneously, in a way that's non-destructive. Recommended to always have a GlobalPropertyStack in an autoload. Use local property stacks as needed.
15. [Resource Framework](Resource-Framework): When set up for custom resources, provides a unified API to access resources of a particular type by string ID, and allows converting resources from any representation (string/path/resource/instance) to any other. Strongly recommended if you ever come across the need to write resource file paths to a file, or to transfer paths over the network.
16. IJSsonSerializable: Easy, customizable and strongly-typed JSON serialization. Use as needed.
17. Animation tools:

    a. AnimationImporter: Adds a layer of separation between the animations imported from .gltf files and the animations used in-game, to prevent accidental data loss when assets change. Strongly recommended for any project using animations from gltf files, and doubly so if working in a team.
    
    b. AnimationTimingTool: Allows for animation sections to be re-timed. This is done by adding "control keyframes" at key points in the animation, dragging them around the timeline, and applying the change to all other keyframes. Can be used together with the AnimationImporter to retain the timing changes even after the animation is reimported.

18. ControlConstraint: A node that allows you to configure another control to constrain its position in some way -- for example, clamping to the bounds of the screen, or moving to avoid overlapping other controls.

19. [FormattedLabel](Data-Framework#formattedlabel): An extension of RichTextLabel that has built-in data binding behavior, and post-processing functions such as automatic font size. Strongly recommended to use for all labels.

20. Screen: Provides a standardized way of creating and layering user interfaces. Strongly preferred over layering different screens with ZIndex or CanvasLayers, as it also adjusts input priorities so the front-most screen grabs user input. Requires a GlobalPropertyStack.

21. UserInterface: Provides a standardized way to create interactable UI elements, with support for local and online multiplayer. Pairs well with Screen, the GdfInputSystem and Rooms. Requires a GlobalPropertyStack and GdfRpcSystem.

22. StyleBoxNPatch: Alternative to StyleBoxTexture which has more options (resolution control, and a arbitrary number of slices in either axis)

23. `PackedScene.GdfInstantiate()`: **Strongly recommended to use in place of the regular `PackedScene.Instantiate()` method -- always**. Emits an additional notification (`GdfConstants.NotificationDeepSceneInstantiated`) on _all_ nodes deep inside the scene. Required for the initialization of many.

Note that this also applies to `SceneTree.ChangeSceneToPacked()`, which uses the vanilla Instantiate function under the hood. Instead, instantiate via `GdfInstantiate` and change via `ChangeSceneToNode`

24. `TryConnect`/`TryDisconnect` extension methods on GodotObjects. Connects or disconnects only if necessary. Avoids an error printed if the signal has already been connected or disconnected, or if the object is no longer valid.

25. `IsNullOrEmpty()` extension method on `StringName`. Recommended if you're not 100% certain if a StringName is going to be non-null.

26. `SingletonNode<T>` class: Useful if you want an easy-to-access static reference to an autoloaded node.