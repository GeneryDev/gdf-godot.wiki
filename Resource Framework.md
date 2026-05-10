GDF-Godot provides utilities to more efficiently use and organize resources in your project.


# Recommended project structure
Before introducing the resource-related systems in this framework, you should be familiar with the project structure that the GDF-Godot framework as a whole recommends and is designed for:

* ![](assets/icons/godot/folder.svg) `res://`
  * ![](assets/icons/godot/folder.svg) `addons/` Add-ons directory
    * ![](assets/icons/godot/folder.svg) `gdf-godot/` The location of the gdf-godot plugin.
  * ![](assets/icons/godot/folder.svg) `resources/` All the resources created in-engine, for use by Godot, **organized by resource type**. i.e. curves, UI themes, audio buses, custom resources. Excluding scenes and godot shaders.
    * ![](assets/icons/godot/folderbrowse.svg) `skies/` (example, all your Sky resources)
    * ![](assets/icons/godot/folderbrowse.svg) `environments/` (example, all your Environment resources)
    * ![](assets/icons/godot/folderbrowse.svg) `materials/` (example, all your Material resources)
    * ![](assets/icons/godot/folderbrowse.svg) `items/` (example, all your custom Item resources for your game)
    * ![](assets/icons/godot/folderbrowse.svg) `achievements/` (example, all your custom Achievement resources for your game)
    * ![](assets/icons/godot/folderbrowse.svg) etc...
  * ![](assets/icons/godot/folder.svg) `scenes/` All the scene files. This doesn't just include levels, but also any prefabs, ui elements, and vfx scenes. Use subfolders for better organization.
    * ![](assets/icons/godot/folder.svg) `levels/` Entire scenes meant for the game to be loaded into.
    * ![](assets/icons/godot/folder.svg) `objects/` Prefabs, reusable in other scenes. Not limited to 3D objects - logical objects are also allowed.
    * ![](assets/icons/godot/folder.svg) `ui/` Folder dedicated to UI elements and dialogs.
    * ![](assets/icons/godot/packedscene.svg) At the root of this folder, keep important scenes such as a global autoload scene and the scene the game boots up on.
  * ![](assets/icons/godot/folder.svg) `scripts/` All your scripts/code specific to your project

Organizing your project this way not only allows easier searching of things by their type, but also organizes files in a way that's easier for code to scan the project and make sense of each file. After all, resources in Godot can be a wide variety of types, but as they're all saved with the same extensions (`.tres`, `.res`, with very few exceptions), it's not easy to determine the resource type inside a file without loading it.

With a project following this structure, the Resource Framework in GDF-Godot provides a couple utility systems:




# Resource Libraries

## Problem: Resource representation
Resources in Godot can exist or be represented in multiple ways:
1. A **file path** (`res://` or `uid://`)
2. A loaded **instance of the resource**.
3. And often in games, an **identifier string** that's in a much simpler and shorter form than the full file path.

Each of these forms has different purpose and is used in different places.

1. File paths are the primary form required to obtain an instance of the resource (via `GD.Load()` or `ResourceLoader`), but can be unsafe to send over a network if you don't do any validation to ensure a peer is not asking to load an unrelated resource. It's also prone to breaking if you reorganize your files into different folders.
2. Loaded instances of a resource tend to have all the information you could possibly need from them, as they could be script instances and hold structured data of any type you need. However they cannot be safely serialized into save files or sent over the network -- they're impermanent and can only exist as meaningful information in memory.
3. Identifier strings are good for serialization and communication over a network, but you need custom code to convert a string ID into any other usable form.

![](assets/tutorials/resource_representations.png)

However, converting between all of these requires the use of different APIs, some of which are provided by Godot in different classes, and others you must make yourself. This is the main problem that Resource Libraries aim to solve.

## Solution: Resource Libraries
At a high level, Resource Libraries are **typed collections of resource files**. Each resource has a file path, a string ID, and possibly an instance. Resource Library APIs can convert from any form to any other form, including validation to ensure incorrect inputs are properly logged and handled.

This is done by adding a new, lightweight representation of a resource called "Descriptor", to and from which all representations can be converted. In practice, this is a C# struct containing only the string ID. The mappings between IDs and file paths are done through a Resource Library, which will scan for resources in your project in a way you can configure.

![](assets/tutorials/resource_descriptor_representations.png)

## Scene Resources
The problem with resource representations described above is compounded even more when using scenes, as it introduces yet another representation with even fewer links to other forms.

![](assets/tutorials/scene_representations.png)

For some games, there are valid reasons to classify scene instances the same way we do resources. Fortunately, there is another type of Resource Library for this purpose, and it similarly introduces a new Descriptor representation, this time also instantiating the scene it represents.

![](assets/tutorials/scene_descriptor_representations.png)

## How to create

To create a resource library, first take note of the C# type you want it to collect. It can be a subclass of Resource, or Node if you're making a SceneResourceLibrary. If you're going the SceneResourceLibrary route, you can even use an interface if you wish.

Then, create a new class extending one of the following:
* `ResourceLibrary<TRes, TSub>` for resources. Set both TRes and TSub generic arguments to the resource type you selected.
* `SceneResourceLibrary<T>` for nodes. Set the T generic argument to the subclass of node you selected, or an interface you expect nodes in this library to implement.
* `HybridResourceLibrary<T>` for interfaces that can apply to either resources or nodes. Set the T generic argument to the interface you expect this library to contain.
* `JsonResourceLibrary<T>` for resources that implement the IJsonResource and IJsonSerializable interface, designed for resources defined through JSON. Set the T generic argument to the resource type you expect this library to contain.

For the name of the new library class, I recommend be the plural form of the class name you selected. For example: Gradient -> Gradients, ItemType -> ItemTypes, etc.
The idea is to select a name that's easy to type, because you'll need to access static methods inside the class  each time you need to convert from one form to another.

The library class must be partial, as it extends Node and you will need to add it to a scene later.

Inside this new library class, override the `GetLibraryConfig()` method. This should return a new LibraryConfig value containing various settings you can tinker with, but the main field to pay attention to is the Roots field. Roots is an array of values, each representing a location in the project directory to search for resources to include in the library. The first argument in the LibraryRoot constructor is the directory path. Other parameters include:
1. Whether the directory is searched recursively
2. Whether the subdirectories inside the listed directory are retained in the resource ID, as opposed to only using the filename to determine the ID (this only has an effect is recursive is set to true).
3. And a prefix of your choosing to prepend to IDs generated for files under that directory.

You may have multiple roots in a library if you wish.

Additionally, you may want to attach a `[LibraryAccessibleInEditor]` attribute onto your class for tool scripts to have access to this library.

From all of the above, here's an example resource library of Gradient resources:
```CS
[LibraryAccessibleInEditor]
public partial class Gradients : ResourceLibrary<Gradient, Gradient>
{
    public override LibraryConfig GetLibraryConfig() => new()
    {
        Roots = new LibraryConfig.LibraryRoot[]
        {
            new("res://resources/gradients", recursive: true, keepRelativeDirs: true)
        }
    };
}
```


Once the resource library is defined in code, you'll need to add it to an autoloaded scene. Create a new node, attach the new library script, and give it a descriptive name. I suggest having a dedicated "Resource Libraries" node, containing all your resource libraries as children.

## How to use

The ResourceLibrary classes all have a selection of static methods you can use to obtain descriptors. These are:
* `bool IsIdValid(StringName id)`: Returns whether the given ID corresponds to a resource in the library.
* `bool IsPathValid(string path)`: Returns whether the given path corresponds to a resource in the library.
* `FromPath(string path)`: Returns the descriptor corresponding to a given file path. If the given path is invalid, an error is logged and the fallback descriptor is returned.
* `FromId(StringName id)`: Returns the descriptor corresponding to a given identifier. If the given id is invalid, an error is logged and the fallback descriptor is returned.
* `FromIdOrPath(Variant id)`: Returns the descriptor corresponding to a given path or identifier. If the given value is neither a valid ID nor path, an error is logged and the fallback descriptor is returned.
* `From(???)`: Returns the descriptor corresponding to a given resource, instance, or any object from which a descriptor for the current library can be determined. The types of overloads will depend on the type of ResourceLibrary the library extends (scene libraries, for example, have overloads for PackedScene and the generic TSub parameter). If no descriptor can be determined, an error is logged and the fallback descriptor is returned.
* `string GetPathForId(StringName id)`: Converts from an identifier to a file path. If not valid, an error is logged and null is returned.
* `StringName GetIdForPath(string path)`: Converts from a file path to an identifier. If not valid, an error is logged and null is returned.
* `List<StringName> CollectAllIds(List<StringName> output)`: Collects all stored resource IDs and adds them into the given List (or a new list if none is passed). Returns the list.
* `List<Descriptor> CollectAllIds(List<Descriptor> output)`: Collects all stored resource descriptors and adds them into the given List (or a new list if none is passed). Returns the list.

Descriptors themselves have a variety of properties and methods to convert to other forms. These are:
* `bool IsEmpty {get;}`: Returns whether the descriptor represents an empty or invalid resource.
* `StringName Id`: The identifier corresponding to the resource.
* `string Path {get;}`: Returns the file path of the resource.
* `TRes Resource {get;}`: Loads and returns the resource at the given file path. The resource may be cached depending on the library configuration. (Only for `ResourceLibrary` and `HybridResourceLibrary`)

`SceneResourceLibrary` descriptors have an extended set of properties and methods:
* `PackedScene Scene {get;}`: Loads and returns the packed scene at the given file path. The resource may be cached depending on the library configuration.
* `SceneSummary Summary {get;}`: Loads and caches the SceneSummary resource attached to the given scene (See Scene Summaries)
* `T Reference {get;}`: If the scene has a SceneSummary, reconstructs the root node of the scene and returns it, to be used as reference for the scene, without needing to load or instantiate the entire scene. This reference node is cached and remains in memory for the remainder of the process. (See Scene Summaries)
* `T New()`: Instantiates the scene (via `GdfInstantiate()`)

`HybridResourceLibrary` descriptors are a hybrid of the two. They contain all the same properties `ResourceLibrary` descriptors do, as well as:
* `bool IsScene {get;}`: Returns whether the resource represented is a PackedScene, determined by the file path ending in `.tscn`. This is useful as scenes tend to be much more expensive to load and keep in memory than other resources.
* `SceneSummary Summary {get;}`: If the represented resource is a PackedScene, loads and caches the SceneSummary resource attached to it (See Scene Summaries)
* `T Reference {get;}`: Returns an object of instance T from the resource, in different ways. If the resource itself implements T, it is returned. Otherwise, if it is a packed scene, uses its SceneSummary to reconstruct the root node and return it, assuming it extends T. (See Scene Summaries)


# Scene Summaries

I'll be blunt, this one is kind of cursed. I'm not going to try to convince you to use this weird design pattern, but I'll establish the use case, the problems it encounters and how Scene Summaries fixes them.

## Problem: Scenes weren't meant to be used as resources, but...

Godot's design makes a clear distinction between resources and scenes: **Resources provide data**, **Scenes provide functionality**. This much is clear.

Let's say we want to implement weapons in our game. You may have a WeaponType Resource that contains information such as name, description, icon, stats, etc.. This data is useful for displaying weapon information outside of gameplay, such as in an inventory screen, a shop, or item list.
However, when you want to bring a weapon into gameplay, you'll need a lot more complex data in the form of nodes: MeshInstance3Ds for the weapon's visuals, AnimationPlayers for weapon animations, particle emitters, hitboxes, and even scripts for very special weapons.

Adhering to the Resource/Scene distinction, you'd need two classes: a WeaponType Resource, and (maybe) a WeaponInstance Node. Then for each unique weapon, you need two files: one is a resource, another is a scene. Both of these need to be linked together in some way, so you can instantiate a WeaponInstance scene from a WeaponType resource, or retrieve the WeaponType that a particular WeaponInstance represents.

One appealing solution is to ditch the Resource altogether and make a "Weapon" Node type, containing all the info you used to have in the Resource. This script would now be attached to the root node of your weapon scene, and thus you've effectively bundled the data and functionality together into a single file.
If you need to display information about the weapon in some kind of menu outside of gameplay, you simply need to instantiate the scene (or cache an instance of it that never enters the scene tree!) and access the root node, ignoring everything else in the scene.

This approach seems perfect! Too perfect... there must be a catch. And there is.

To explain the flaw in this approach, you must understand how Godot loads resources, especially in PackedScenes:

Every resource file in Godot (including packed scenes) has a section containing "external resources". These are dependencies, things that _must_ be loaded first before this resource can be loaded. When it comes to scenes, every resource, used by every node in the scene, is a dependency of the PackedScene. So even if you intend to only use the node at the root of the scene (even if you delete all other nodes after instantiating), everything else must be loaded into memory before you even get the chance to instantiate the scene. What's more, resources that allocate memory on the GPU such as textures are also allocated before they're used. The presence of textures in VRAM is tied to the mere existence of Texture resources -- **not** to the active use of these resources by nodes.

This means, in short, that every single thing that's **not** the scene's root node is required to be loaded before you even have access to the root node, or even to the PackedScene that contains it. For larger games with lots of items and textures, it unfortunately means that you must load everything that all weapons could ever use, even if you only need the root node to list of all the items' names in a weapon select screen, for example.

Obviously if you keep the scenes simple and without any large textures as part of the child nodes, the extra cost is negligible. But such a limitation is far from ideal.

## Solution: Scene Summaries
GDF-Godot provides a system called Scene Summaries. Scene Summaries are an automated way to save certain scene data in an external resource, in a way that makes it possible to reconstruct only the most important parts, without needing to load the entire original scene and its dependencies. This is done seamlessly, in a way that's almost invisible to someone editing a scene in the editor.

The main class of interest here is the `SummarizableScene` abstract class. This class extends Node, and when used as the root of a scene, will save a `SceneSummary` resource alongside the scene file. The file path of the summary is the same as the scene, but with `.summary.tres` appended at the end (the `.tscn` extension remains before the appended section).

To create a summarizable scene node, create a class extending `SummarizableScene`. This class must be a tool script to work, so add the `[Tool]` attribute to the class.

By default, the summary will have nothing of interest, but that is because it needs to be told what properties from the root node to include in the summary. This is done via the `[StoreInSummary]` attribute on fields/properties. 

Example class:
```CS
[Tool]
public partial class TestSummarizable : SummarizableScene
{
    [StoreInSummary] [Export] public string Description;
    [StoreInSummary] [Export] public string[] Tags;

    [StoreInSummary] [Export] public int Number;
    [StoreInSummary] [Export] public Texture2D Icon;

    [Export] public AnimationPlayer AnimPlayer;
}
```

Something important to note for subclasses of SummarizableScene (or any script for that matter) is to ensure you do _not_ break callback methods to superclasses (for example, `_EnterTree`, `_ValidateProperty`, `_Notification`). If your subclass overrides these methods, they should always call the method on the base class (`base._EnterTree()`, etc.)

Another important thing to note about `[StoreInSummary]`: by default, fields/properties saved to the summary file are **saved only in the summary, not in the scene**. When the scene is instantiated, saved properties will be copied from the summary to the scene, making the summary file the source of truth regarding these properties. This is a deliberate decision to avoid duplicate and redundant data that can become out of sync if you edit either the scene or summary through external means such as text editors or version control.
If you must have a property remain saved in the scene whilst also appearing in the summary, you can change the `AlsoStoreInScene` property in the StoreInSummary attribute to true.

## Getting Summaries
You can retrieve a scene's summary via the `SceneSummary.From(string scenePath)` method. Given a scene file path, it will load and return the SceneSummary resource. This resource isn't too particularly useful at the moment, but it does have a `ConstructRootInstance()` method which you can use to reconstruct the root node from the saved information. This will create a node with the original script, name and included properties as the original scene, all without having to load or instantiate the full scene.

Resource libraries have direct integration with scene summaries as well: SceneResourceLibrary descriptors have a `Summary` property that can retrieve the summary resource (cached). They also have a `Reference` property, which refers to the root instance as reconstructed by `ConstructRootInstance()` (cached too). HybridResourceLibrary descriptors too, use the constructed root instance in the `Reference` property for scenes.

This means you can safely use scenes' root nodes as resources that can hold data, and make that data accessible without loading the full scene; all while keeping a strong link between the resource and the scene it describes.