# Data Framework

The Data Framework is a set of tools and practices that enable you to better structure the data in your game.
The primary motivation behind this framework is to enable the **separation of data from how it's used or presented** (for example, player names vs a player list interface, player health vs a health bar, item descriptions vs item tooltips). This framework provides a set of APIs to expose specific data on your custom code, as well as a set of nodes to act as the "glue" between your data and the presentation layer.

## Problem: The "Builder Script"
Godot tutorials, literature and even official documentation is full of code that follows this pattern:
1. A script updates a property stored internally (such as health)
2. Immediately after updating the value, the script accesses a Control node (either via a hardcoded node path, unique name or exported Node property) and updates a property of it (such as a Label's Text, or a ProgressBar's Value).

There are occasionally variations of this pattern for more complex scripts that have multiple values to display. They may also have a dedicated "update all visuals" function that's called when a value is updated. The natural evolution of this pattern is a dedicated "Builder Script", whose sole purpose is to "update all visuals" to match the data.

While this pattern is serviceable for tutorials and even small games, it's an absolute pain to work with over a larger project, especially if the game has a lot of data to display, and a lot of different places to display it with different layouts and formats.

Using hardcoded paths, unique names or even exported node properties all have the same issue: it's forcing every UI "scene" to have all of the controls it edits accessible within the same scene. No sub-scenes for shared elements, otherwise you'll either have to use the prone-to-breaking Editable Children feature, or a new Builder Script™ to handle just the shared elements.
> _(want to have a reusable scene that displays a cool list under the item description to show its stats? oh, too bad, can't make it reusable with ItemDisplayBuilder. Let's make a new ItemStatDisplayBuilder script for that and hook up the previous builder to call the new builder)_

All the data has to be presented the same way, unless you want to add configuration options to your builder script
> _(does your data include both a short and a full name? if so, which name should the Label be populated with?)_

It also forces you to have at most one Control that displays any one thing
> _(want to display the name in two places in the tooltip? Too bad we only thought to add one NameLabel property to the builder script. Should we make it a list now? But we'll have to update all existing usages. What about a NameLabel property and then a ExtraNameLabels list property?)_

And any time the data has to change hands, from one script to another, it requires custom code that has to know the type of data AND builder you're working with, and has to know where to expect the builder node.
> _(item tooltips have worked in the inventory screen for ages, but now we need to be able to show item tooltips in chat. Oh, the inventory handler can't be reused for chat? let's make the ChatMessageBuilder look for a ItemDisplayBuilder inside the chat message control and call its Setup method with the Item object)_

If you're anything like me this all feels... gross -- especially if you're accustomed to the strongly-typed nature of C# and are a big fan of separation of concerns. All of these cases highlight something about the nature of the problem:

**All we really want in these cases is to define a relationship between a node's property and somewhere to source a named value from.** We don't even really care where we're sourcing the data from: whether it's the real deal, a copy, or a wrapper referencing another data source -- it's _just_ the source of named data.

## The Data Binding
The Data Framework provides an all-in-one solution to your data copying needs: the ![Data Binding](assets/icons/plugin/data_binding.png) **DataBinding** node. It represents a single relationship between a node property of your choosing and somewhere to source the value that gets assigned to it.
![Data Binding in the Inspector](assets/tutorials/data_binding_inspector.png)

At the very top of the inspector you can set the source of your data. The Data Context is a reference to a node that will represent the data container that you want to access. Under that is a Query, with which you can choose what data to retrieve from the context. Usually you'll be trying to retrieve context variables, which are denoted by surrounding them with curly brackets `{}`, and the name is defined by you in the data context.

Under the Binding Target group is where you'll determine what to do with the value. The simplest thing to do is assign it to a property on a node, such as a TextureRect's texture. There's a button in the inspector to show a popup to let you select a property if you'd rather not type it in.
Alternatively, you can choose to emit a signal using the computed value: either as a signal with the value as a parameter, or evaluate it as a boolean and send one of two true/false signals depending on the result.

There's a lot more options for the DataBinding node than that, but these are just the basics to get you started.

### FormattedLabel
GDF-Godot also provides a ![Formatted Label](assets/icons/plugin/formatted_label.png) **FormattedLabel** node that extends RichTextLabel with a lot of built-in quality of life features, including integration with the Data Framework. The text field supports inline data queries with `{}`, so you can insert strings or variables from data contexts directly into text. It's effectively a RichTextLabel bundled with a DataBinding.

## The Data Context

![Data Context](assets/icons/plugin/data_context.png) **Data Contexts** are the data structures that power the Data Framework. In practice, data contexts are any C# type that implements the `IDataContext` interface. They can be nodes or resources, or even non-Godot classes and structs. The interface has several members, all optional:

### Getters
* `GetContextVariable` method: Used to expose variables, which are values of type Variant (so any Godot-compatible value is valid).
* `GetContextString` method: Used to expose strings, typically for human-readable text. There isn't much difference to implementing text as variables or strings in practice, but there are times where this distinction is useful or even necessary.
* `GetSubContext` method: Used to expose single, named data contexts, such as a player's held item.
* `GetContextCollection` method: Used to expose named lists of data contexts, such as items in an inventory.

Each of these are given `string key` and `string input` parameters. The key acts as the name of the thing that's being requested, and the input is an optional string that may be provided by the query for more specificity.

Each method is also required to return a bool. Instead of the return value being the requested "thing", we make use of by-reference parameters. If your method wants to return a value for a specific key, assign it to the output parameter (or in the case of `GetContextCollection`, add an item to the output list) and return `true`.
The return value should reflect whether the key was found in this context to avoid continuing to call other contexts' getters.

Typically, these getter methods will contain a big switch statement for every key that they handle. Each branch returns true, while false is returned as a fallback.
Example:
```CS
bool IDataContext.GetContextVariable(string key, string input, ref Variant output,
        IDataQueryOptions options)
{
    switch (key)
    {
        case "player_id":
        {
            output = PlayerId;
            return true;
        }
        case "player_index":
        {
            output = GetPlayerInfo()?.PlayerIndex ?? -1;
            return true;
        }
        case "peer_id":
        {
            output = GetPlayerInfo()?.PeerId ?? -1;
            return true;
        }
        case "name":
        {
            output = GetPlayerData()?.Name ?? "";
            return true;
        }
    }

    return false;
}
```

The purpose of these getters is not to make an exact copy of all the properties/fields of your script, but rather to make an explicit decision about what data to expose through the Data Framework and what format you need it to be in the output. This gives you freedom to make changes to the internal data structures down the line, while leaving the Data Framework layer intact.

It also allows you to create "spoof" contexts that are implemented as a different C# type, but expose all of the same variables that the original context does. For instance, if you already have a Player Context that represents data about a specific player "now" (during gameplay), you can fairly easily implement a replay or flashback system that shows the state of the game based on recorded data about players at a specific moment in time.


A couple more members related to getters are:
* `UseStringsAsVariables`: If true, Expression Queries that fail to find a variable in this context will use an equivalent string as a fallback.
* `UseVariablesAsStrings`: If true, String Queries that fail to find a string in this context will use an equivalent variable as a fallback.

Both of these are true by default and mean that whether you implement text as a variable or as a string is largely a style choice. However, if you do implement a key as both a variable and a string, you can tailor the output differently for text vs variables. An example might be a "remaining_time" variable. The variable may return the time in seconds as a float and used for animation purposes, while the string may return it formatted as `mm:ss` for purposes of displaying on a label.

### Updating

Another major element of Data Contexts is their ability to notify listeners that the data in the context may have changed. This is crucial, as bindings do not update every frame, only when the context they're connected to sends an update signal.

There's multiple ways to configure your data context to fire update signals:

#### Through Signals
If your data context extends from GodotObject (i.e. is a Node or Resource), you can define an Updated signal, and override `UpdatedSignalName` to return your signal name:
```CS
[Signal]
public delegate void UpdatedEventHandler();
public StringName UpdatedSignalName => SignalName.Updated;
```
By doing this, the data context will be "updated" any time the Updated signal is emitted from your context.


#### Advanced
Another way to define update behavior for your context is to override both `ConnectUpdateSignal` and `DisconnectUpdateSignal`. Do this if your context fires more than one signal, or if you'd rather avoid your context having any internal state such as signal connections.
Example:
```CS
public virtual void ConnectUpdateSignal(Callable callable)
{
    this.Connect(SignalName.Installed, callable);
    this.Connect(SignalName.Uninstalled, callable);
}

public virtual void DisconnectUpdateSignal(Callable callable)
{
    this.Disconnect(SignalName.Installed, callable);
    this.Disconnect(SignalName.Uninstalled, callable);
}
```
If you use this method to connect to signals on other objects such as nodes, be mindful of the possibility that the node you connected to may no longer exist when DisconnectUpdateSignal is called, or that the means to obtain the same node you connected to have changed.

It's also important to make sure all connections/disconnections are unconditional and consistent. That is, don't add a condition for connecting to a specific signal based on a property of the node, because that property could change while a binding is already connected and won't attempt to reconnect.

### Inheritance

Data Contexts can define a `ParentContext` property -- another IDataContext from which to get variables, strings, sub-contexts and collections if a query doesn't find anything in the current context. Do note, though: Inheritance does not guarantee that a context will trigger an update whenever the parent updates. If a context with a parent must update with its parent, be sure to wire the update signals appropriately.


### Equality

Data Contexts can define a method to compare equality with another data context: the `ContextEquals` method. By default, contexts are equal by using the default `==` operator (merely checking if the references are equal). However, you can define different conditions for two contexts to be equal. Use this to determine whether two contexts "represent the same thing".

This is used in some more advanced systems of the Data Framework, particularly in Node Factories.


## Node Factories

Another role commonly filled by "Builder Scripts" is instantiating packed scenes, one for each element of some list, and adding the created nodes to a container. Especially on big projects, writing similar code for every type of list you ever want to display can be a huge hassle. Fortunately, the Data Framework has another convenient solution for this: Node Factories.

![Node Factory](assets/icons/plugin/node_factory.png) **Node Factories** are nodes that can automatically instantiate scenes corresponding to each item in a collection. These collections are user-defined and can contain data contexts for anything you could want.

Similarly to Bindings, Node Factories require a Data Context to grab data from, as well as a query. Though, unlike Bindings, the queries in Node Factories are usually one of two types:
1. Collection queries grab contexts from collections, which can contain any number of data contexts. This could be, for example, an "items" collection from an inventory context that represents each item in an inventory.
2. Sub Context queries grab a single context, from a sub context query on the source context. This could be, for example, a "held_item" sub context on a player to show information about the single held item.

Whichever of these two query types you pick, the Node Factory will generate an ordered list of contexts it is then tasked to create nodes for.

The way a ![Node Factory](assets/icons/plugin/node_factory.png) **NodeFactory** creates nodes is through ![Node Factory](assets/icons/plugin/node_template.png) **NodeTemplate** nodes. Node templates can be placed anywhere in the tree and each contain a reference to a single PackedScene. NodeFactory nodes can then reference NodeTemplate nodes in one of two ways:

1. Node Factories can reference a single "Default Template", which it will use to instantiate scenes for all elements in the collection.
2. Node Factories also can define a list of "Conditional Templates". A conditional template is comprised of an expression query and a path to a NodeTemplate node. The NodeFactory will execute the query on each collection element, and if the query evaluates to true, will use the corresponding template node. If no conditional templates' queries succeed for a given item, the default template will be used instead.

Once a NodeFactory has created a node (instantiated a scene) for an element, it will do a couple things:
1. It will "inject" the data context corresponding to that collection element, into the instantiated scene. This will allow the instantiated scene to have access to all the data about that object, and set properties for that object via Bindings (See Injection section).
2. The node will be added as a sibling of the NodeTemplate it came from.

Node Factories also have several other features to note, including but not limited to:
1. Automatic updates: When the source data context is updated, the collection will also be re-evaluated and the created nodes will be refreshed.
2. Node reuse: If the source data context is updated and elements are added/removed from the collection, already-created nodes are reused based on various criteria. These criteria include whether data contexts are equal, so only new elements instantiate scenes.
3. Automatic sorting: The order of created nodes in their container can automatically replicate the order in the source collection, even if the order changes after creation.
4. Deferred instantiation: You can set a maximum number of nodes created in a single frame, and an interval at which new nodes are created. This can reduce lag spikes when instantiating very large collections.

## Injection

Injection is the primary mechanism by which data contexts are passed around from one scene to another. Injection requires a node implementing the `IDataContextInjectable` interface, but in most cases you can use the built-in ![InjectableDataContext](assets/icons/plugin/data_context_injectable.png) **InjectableDataContext** node.




## Parameterized Data Contexts
Parameterized Data Contexts are Data Contexts that don't need more than a couple of primitive Variant values (such as numbers, strings and Godot value types) to have full access to all the data they intend to expose, usually sourced from global (static) data structures for your game. Some examples are:
1. A Player Context that only needs a PlayerId int to access all their relevant player data in your game.
2. An Item Type Definition Context that only needs an ItemId string to access all relevant data such as name and description.
3. A Game State Context that sources all its data from singletons or static fields.

In other words, parameterized data contexts are contexts that have minimal internal data to represent what they are, and can be constructed easily, provided you know the context type and have the relevant parameters to build it.