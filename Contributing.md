WIP

# Style Guide

## Dos and Don'ts
* **Don't** use direct node paths in code (`GetNode()` with a constant path), nor `GetChild()` with a hardcoded index. Neither should you use the built-in "Unique Name in Owner" feature for nodes. Code should not dictate the names of nodes, nor a specific order children should be in. Nodes have a type, which you'll already be checking due to the strongly-typed nature of C#.

    **Do** use exported Node properties so the user has a chance to set a direct reference to the node. Alternatively, if applicable, use `GetChildOfType<T>()` on a node to get the first child node of a specific C# type, or `GetComponent<T>()` for more complex structures (which is a good replacement for "Unique Name in Owner" specifically designed for C#'s strengths).

* **Don't** use `[ExportCategory]`. Categories imply a separation of concerns on the level of multiple scripts/classes -- if a single class is in charge of things so varied that it warrants different categories, there's a good chance that class is doing too much on its own and would probably work better as multiple.

* **Avoid** making methods that instantiate `List<T>` or Godot `Array`s just to return them.
    ```CS
    public List<int> GetRange(int from, int to) {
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
    public List<int> CollectRange(int from, int to, List<int> output) {
        output ??= new();
        for (var i = from; i <= to; i++)
        {
            output.Add(i);
        }
        return output;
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