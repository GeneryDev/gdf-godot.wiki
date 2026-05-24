WIP

# Style Guide

## Dos and Don'ts
* **Don't** use direct node paths in code (`GetNode()` with a constant path), nor `GetChild()` with a hardcoded index. Neither should you use the built-in "Unique Name in Owner" feature for nodes. Code should not dictate the names of nodes, nor a specific order children should be in. Nodes have a type, which you'll already be checking due to the strongly-typed nature of C#.

    **Do** use exported Node properties so the user has a chance to set a direct reference to the node. Alternatively, if applicable, use `GetChildOfType<T>()` on a node to get the first child node of a specific C# type, or `GetComponent<T>()` for more complex structures (which is a good replacement for "Unique Name in Owner" specifically designed for C#'s strengths).

* **Don't** use `[ExportCategory]`. Categories imply a separation of concerns on the level of multiple scripts/classes -- if a single class is in charge of things so varied that it warrants different categories, there's a good chance that class is doing too much on its own and would probably work better as multiple.

* **Avoid** making methods that instantiate `List<T>` or Godot `Array`s just to return them.
    ```CS
    public List<int> GetRange(int from, int to)
    {
        var list = new List<int>();
        for (var i = from; i <= to; i++)
        {
            list.Add(i);
        }
        return list;
    }
    ```

    Instead, **Do** add an "output list" parameter to the method, and expect the caller to provide their own list, only for your method to add items to it. This reduces unnecessary memory allocations and allows the caller to reuse the same list for multiple calls, either to chain lists together without the overhead of copying lists, or to reuse the same list across frames. Generally by convention we name methods like this "CollectX" instead of "GetX".
    ```CS
    public void CollectRange(int from, int to, List<int> output)
    {
        for (var i = from; i <= to; i++)
        {
            output.Add(i);
        }
    }
    ```

* When executing a Godot Expression, **Don't** omit or pass null as the "inputs" Array parameter. Internally, if that method receives a null input array, it allocates a new empty Array. Especially if the code is called frequently, this results in unnecessary memory allocations.

    Instead, **Do** allocate an empty Array in a static field or the like, and reuse it for your Execute calls without inputs.

* In frequently called code, **Avoid** implicit conversions between `string` and `StringName`, or to `NodePath`. These conversions allocate memory. Be aware of the parameter types methods take, and what field/property types you're storing values in. Property/Method/Signal names, node names, group names and meta property names are usually `StringName`. File paths are usually `string`. The `Set` method takes a `StringName`, while `SetIndexed` takes a `NodePath`. Animation names are an odd one, as they were `string` up until Godot 4.6, when they switched to `StringName`.
    ```CS
    var lifetime = this.GetMeta("lifetime").AsSingle(); // implicit conversion happens on method call
    ```

    Instead, **Do** the conversion once, cache it, and use the converted value. Example:
    ```CS
    public static readonly StringName MetaNameLifetime = "lifetime"; // implicit conversion happens at class initialization

    //...

    var lifetime = this.GetMeta(MetaNameLifetime).AsSingle();
    ```

* **Always** initialize Array and Dictionary exported properties to an empty instance. Godot does some _weird_ things with collections which are out of the scope of this document.
* **Don't** make exported properties of type `Variant` that are initialized to a non-null default value. Godot does not like them. i.e.
    ```CS
    [Export] public Variant Cooldown = 5;
    ```
    There isn't a good fix. Not even `_ValidateProperty` can shield you from issues down the line.
    
    **Do** leave it null by default, or set a specific type for it.

* **Don't** misuse `_GetPropertyList` and `_ValidateProperty` to add properties or change the types of existing properties in a way that would result in data loss when opening and saving the scene in Recovery Mode (tools scripts disabled).

    **Always** design your tool scripts in such a way that all data is stored in properties which are defined explicitly in code as members of the class (properties/fields with `[Export]`).

    For instance, you can use `_GetPropertyList` to add new properties, so long as the values used by `_Get` and `_Set` methods are stored in another **exported** property (a dictionary for instance). You can hide that exported property from the inspector via `_ValidateProperty`, but the important part is that if you were to remove the `[Tool]` attribute from the class, or open the project in recovery mode, all the properties' values would still exist somewhere.

    Similarly, when using `_ValidateProperty` to change the type of a property, ensure the original, non-modified type of the property is broad enough to hold all types you programmatically change the property to. For instance, don't use `_ValidateProperty` to convert an `int` property to a `Resource` property; convert a `Variant` property to an `int` or `Resource` property, as Variant can hold both ints and resources. Just be mindful of the previous bullet point about setting default values to Variant properties.

* **Don't** directly set the usage flags of properties when using `_ValidateProperty`.
    ```CS
    public override void _ValidateProperty(Dictionary property)
    {
        base._ValidateProperty(property);
        var propName = property["name"].AsStringName();
        var usage = property["usage"].As<PropertyUsageFlags>();

        if (propName == PropertyName.HiddenProperty)
        {
            usage = PropertyUsageFlags.NoEditor;
        }
        property["usage"] = Variant.From(usage);
    }
    ```
    Instead, **Do** use bitwise operators to add and remove the specific bits you intend to change. Use `|=` to set flags, `&= ~(flag)` to unset flags.
    ```CS
    public override void _ValidateProperty(Dictionary property)
    {
        base._ValidateProperty(property);
        var propName = property["name"].AsStringName();
        var usage = property["usage"].As<PropertyUsageFlags>();

        if (propName == PropertyName.HiddenProperty)
        {
            usage &= ~PropertyUsageFlags.Editor;
        }
        property["usage"] = Variant.From(usage);
    }
    ```

* When overriding virtual methods, especially Godot callbacks (`_Ready`, `_EnterTree`, `_Process`, `_Notification`), **Avoid** breaking calls to superclasses' implementation. In other words, if your IDE automatically adds a line to call the base class's version of the method you're overriding, **don't** remove it. And if it doesn't, add it. It's up to you to determine where to call it in relation to your subclass code, but you should **never not call the base method**.
    ```CS
    public override void _Ready() {
        // subclass stuff here?
        base._Ready(); // KEEP THIS CALL
        // or here?
    }
    ```
    It does not matter whether the superclass actually has an implementation for that method or not. That fact can change in the future, and things shouldn't break just because a method was added to a superclass that was retroactively removed from subclasses.

    A few acceptable exceptions are:
    * If the subclass directly extends one of Godot's types. Godot base types have no code in these virtual methods. Though, do be mindful if you ever change your subclass to extend from another, non-Godot class.
    * If your subclass is intended to completely override behavior that the superclass provides. Though, consider whether a subclass really is appropriate in this case.

* **Avoid** storing Node or scene-specific data in Resources. Resources in Godot are designed to be unaware of the scene they live in, to enable the resource to be reused for different instances of the same scene.

    Instead, do use `NodePath` properties if you must reference a node. If you need to cache certain scene-related information, consider doing so in the Node using the resources rather than the resource itself.