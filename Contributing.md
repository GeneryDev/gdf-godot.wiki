# Style Guide

## Dos and Don'ts
* **Don't** use direct node paths in code (`GetNode()` with a constant path), nor `GetChild()` with a hardcoded index. Neither should you use the built-in "Unique Name in Owner" feature for nodes. Code should not dictate the names of nodes, nor a specific order children should be in. Nodes have a type, which you'll already be checking due to the strongly-typed nature of C#.

    **Do** use exported Node properties so the user has a chance to set a direct reference to the node. Alternatively, if applicable, use `GetChildOfType<T>()` on a node to get the first child node of a specific C# type, or `GetComponent<T>()` for more complex structures (which is a good replacement for "Unique Name in Owner" specifically designed for C#'s strengths).

* **Don't** use `[ExportCategory]`. Categories imply a separation of concerns on the level of multiple scripts/classes -- if a single class is in charge of things so varied that it warrants different categories, there's a good chance that class is doing too much on its own and would probably work better as multiple.

* **Avoid** making methods that instantiate `List<T>` or Godot `Array`s just to return them.

    Instead, **Do** add an "output list" parameter to the method, and expect the caller to provide their own list, only for your method to add items to it. This reduces unnecessary memory allocations and allows the caller to reuse the same list for multiple calls, either to chain lists together without the overhead of copying lists, or to reuse the same list across frames. Generally by convention we name methods like this "CollectX" instead of "GetX".
