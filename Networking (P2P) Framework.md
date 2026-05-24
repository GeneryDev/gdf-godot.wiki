# Networking (P2P) Guide

The primary GDF-Godot implements networking functionality for games is through a [Peer-to-Peer](https://en.wikipedia.org/wiki/Peer-to-peer) model, as it works fairly well with Godot's networking APIs, and is the easiest to use.
In short, a **peer-to-peer** game functions by delegating different tasks to different game clients (peers), and handling synchronization of important information to all other peers.
This is in contrast to a **server-client** model, in which one one "server" runs all the game logic, and one or more "clients" receive messages from the server to determine what to show the user, occasionally sending information back to the server for processing inputs.

This document is split into four parts:
1. We'll review the high-level concepts involved in the Peer-to-Peer game model.
2. We'll then explain the built-in features Godot provides for enabling multiplayer in games, as well as how to use them effectively.
3. We'll explore the limitations Godot's networking features impose.
4. And finally, we'll introduce the new networking features and frameworks GDF-Godot provides on top of Godot's own, that improve the process of using Godot's set of features and bypassing or managing its limitations.

# Concepts: Room vs Peer vs Player

Whereas developing a game for singleplayer or even local co-op allows us devs to take shortcuts and access any data from anywhere, developing for network connectivity requires splitting your game into three parts, each with different responsibilities. These parts are:
* **Room**
	We call a "room" a collection of game clients connected over the same network.
	A room is created by a "host", which handles the most important parts of the game such as progression and enemy AI. Other game clients can connect to a room to play over the network.
* **Peers**
	A peer is every game client connected to a host's room. In the Peer-to-Peer model, this includes the host themselves.
This term is sometimes used interchangeably with **Client** to refer to a single game process running on a machine, outside of networking contexts. They aren't exactly the same concept, but most of the time it's safe to assume there's a 1 to 1 relationship between game clients and peers.

	Each peer has a unique integer ID, obtained by calling a node's `Multiplayer.GetUniqueId()`. Always returns 1 for the host. This will be referred to as a **Peer ID**.
* **Players**
	A player is different from a "peer" or client, specifically because you may want to support local co-op, which would require supporting multiple players in the same game client.

Each of these concepts have their own responsibilities, which would otherwise blend together in a strictly single-player game. For example:
* Game UI is handled by the **Client**, and has full access to all the information about the players that are playing on that client. Cursor position is also a property of the client, for example.
* Player input state is (usually) a property of the **Player**, as multiple players should be able to control multiple characters independently.
This is especially true when supporting multiple controllers, though note that some input devices only support one copy per client (you can't have multiple mouse cursors in a single client, and Godot does not support input from multiple keyboards at a time).
GDF-Godot's input system supports different players controlling their characters by using different keys on the same keyboard, to bridge this gap.
* Mob AI is handled by the **Room**, or more specifically, the host's client.
* Game state or progression carried across different scenes is handled by the **Room**.
* Synchronization between clients happens on a **Peer-to-Peer** level. There's no concept of synchronizing things from one player to another, since in the case of local co-op, multiple players belong to the same client and thus have no need to synchronize data.

Defining things this way also allows for hybrid online/local multiplayer, where multiple people can play on the same game client, whilst also playing with other people online. You could have 1 room with 2 game clients (peers), each with 2 players for a total of 4 players. This model also naturally allows for the existence of "spectators", as peers with zero players.

A strictly singleplayer game can also technically be thought of in these terms, as having one implicit room, with one peer (being the game client itself), having one player.

# Godot Networking Concepts

Godot provides a pretty comprehensive set of built-in features for implementing peer-to-peer networking in games. Actually connecting clients into rooms is something that will need to be handled differently depending on your game's requirements, so this seciton of the document will only focus on the concepts needed to implement synchronization during gameplay.
Here are the main concepts to learn:

## Games running in parallel
In Godot, there is **no built-in synchronization** by default between clients connected on the same network. Each client runs their own copy of the game locally. It's up to the game's developers to introduce synchronization by using Godot's built-in networking features.

## Multiplayer Authority
Every node has an integer value called its "Multiplayer Authority". This directly corresponds to a Peer ID.
This value **does nothing on its own**, but it allows your code to delegate specific node functionality to different peers.

You can access this multiplayer authority value via the following Node methods:
* `GetMultiplayerAuthority()`: Gets the node's multiplayer authority - the peer ID responsible for this node.
* `SetMultiplayerAuthority(int)`: Sets the node's multiplayer authority to the given peer ID. Applies recursively on all child nodes.
* `IsMultiplayerAuthority()`: Returns whether this node's multiplayer authority matches the local client's peer ID.

Note that these methods only access and change the authority in the current game client. It's the responsibility of the developer to ensure all nodes have consistent authorities across all clients in the first place.

By default, all nodes start with a multiplayer authority of 1, meaning the host, or in the case of singleplayer, the local game client.

## MultiplayerSynchronizer
[A built-in node](https://docs.godotengine.org/en/stable/classes/class_multiplayersynchronizer.html) that automatically synchronizes properties in a regular interval. This uses the node's multiplayer authority to determine whether to send synchronization signals (if the local peer is the authority of this node), or receive (otherwise).
When you have this node selected in the editor, a tab appears on the bottom panel of the editor called "Replication". From it, you can select properties of nodes to synchronize.

This is particularly useful for syncing stuff such as character or projectile position/rotation.

> Even though the replication interface doesn't show non-exported properties, you can manually type in the node path to the property to add it. Note that this node doesn't support synchronizing resources - that needs to be done through other means.
{.is-info}

> There is a bug with the MultiplayerSynchronizer, where if, for any reason, a MultiplayerSynchronizer node in one client is spawned much later than in the authority's client, that synchronizer will fail to function on the client that was delayed, indefinitely.
> [Details here](https://github.com/godotengine/godot/issues/68407#issuecomment-1434256348).
> This is due to the internal workings of the multiplayer synchronizer which, when acting as the authority, requests information about _every_ synchronized node from _every_ peer, and keeps a cache. If a copy of the synchronizer does not exist in another client at that time, it will fail to synchronize data to that client.
> There is a workaround, which is to remove the MultiplayerSynchronizer from the tree and re-add it, when you know the node is ready on the other peers.
> This workaround is implemented automatically by a custom `GdfMultiplayerSynchronizer` node in GDF-Godot, with the `FixLateEntrySyncing` property set to true.
{.is-warning}

## MultiplayerSpawner
[A built-in node](https://docs.godotengine.org/en/stable/classes/class_multiplayerspawner.html) for syncing spawned objects.
Generally I don't recommend using this. It's very limited in what you can do to the spawned nodes and most of the time you can get away with implementing network functionality directly at the site that would trigger the spawner in the first place.

GDF-Godot will provide better alternatives to this.

## RPCs
The two built-in nodes provided by Godot for multiplayer provide ways to keep certain things synced passively. However, a lot of the time you'll want to send one-time messages to other peers through code. RPCs are Godot's third high-level multiplayer feature, designed for this specific use case.
[RPCs (Remote Procedure Calls)](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html#remote-procedure-calls) are a way to "call a method on other peers". In practice, they work very similarly to `Call()` methods, but using `Rpc()` instead: you call it on a node, with the name of the method you want to call, and a list of arguments to pass into it.
By default, if set up correctly, this will call the method, on that node, in all connected clients.
There's also an `RpcId()` variation which takes in a Peer ID as the first argument, and will call the method _only_ on the peer with that ID.

Calling a method via an RPC requires that method to be annotated with the `[Rpc]` attribute.

> The official documentation examples omit a lot of these parameters as optional.
> Though, when marking a method with the RPC Attribute, **please type out all of the parameters explicitly**. They're all fairly important and give a lot of information about how the method is used at a glance.
{.is-info}

The Rpc attribute has several parameters, all of which are important to learn:
* `RpcMode`: One of:
	* `Authority`: The RPC can only be invoked by the client that has authority over the node. If any other client tries to invoke this Rpc when it doesn't have authority over the node, the call will fail and an error will be printed.
  * `AnyPeer`: The RPC can be invoked by any client.
  * `Disabled`: The RPC cannot be invoked by anyone (why is this a thing?).
* `CallLocal`: One of:
	* `false`: When this RPC is invoked, the method will not be called on the same client that invoked it.
		This makes `Rpc()` act as "Call this method on everyone except this client", and `RpcId()` behave as "Call this method on the client with this specific ID, unless that client happens to be this one."
	* `true`: When this RPC is invoked, the method will be allowed to be called on the same client that invoked it.
* `TransferMode`: One of:
  * `Unreliable`: Packets are not acknowledged, can be lost, and can arrive at any order.
  * `UnreliableOrdered`: Packets are received in the order they were sent in within the same channel. This is achieved by ignoring packets that arrive later if another that was sent after them in the same channel has already been received. Can cause packet loss if used incorrectly.
  * `Reliable`: Resend attempts are sent until packets are acknowledged, and their order is preserved within the same channel. Has a significant performance penalty; try to avoid sending RPCs of this kind every frame.
* `TransferChannel`: The channel index to send the message through. Allows for different "packet lanes" that don't interfere with each other. [More info](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html#channels)

  I recommend you define a static class with integer constants for each of the RPC channels you want to use in your project.

### Timing of RPCs
RPCs received from other peers get executed in a batch once per frame (by default, see [`multiplayer_poll` in SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html#class-scenetree-property-multiplayer-poll)), similar to  `CallDeferred`.
There is one exception - when CallLocal is set to true on the method and an RPC is called on one's own client, the method call is executed synchronously, immediately (similar to `Call`).

### RPC Parameters
RPCs _do_ support parameters of most Variant types. The only unsupported type is GodotObject (including Nodes and Resources, and by extension Callables), so in those cases, you'll likely need to replace the parameters with NodePaths and string filepaths, respectively.
If you need to pass a resource or other data structure that isn't accessible via a path, you can still serialize them and pass them as Godot Dictionaries and Arrays, and deserialize the data on the receiving end.

### Getting RPC sender info
Godot has a built-in method of knowing which peer sent an RPC. `Multiplayer.GetRemoteSenderId()`, when run during an RPC callback, will return the peer ID of the sender.

# High-level API limitations

All three of these built-in multiplayer features (MultiplayerSynchronizer, MultiplayerSpawner and RPCs), operate on one big assumption: that nodes being synchronized/called **have the exact same node path** on all peers. This is because when a message such as an RPC is sent, it includes the node path that it originated from -- this is how the receiving client can find the node to synchronize/call. If the receiving client doesn't find a node at that path, it will fail to synchronize.

Due to this, **node names must be kept consistent across all clients** when they, or any child nodes are expected to send/receive messages over the network. This isn't usually a problem for nodes defined statically in a scene. However, when spawning objects through code, this needs to be handled with special care.

### Picking node names
Recall how adding a node to the scene via `AddChild`/`AddSibling` will, by default, create a randomized name for the new node if the name would otherwise conflict with another another node with the same parent (for example, `<CharacterBody3D#-9223371950821210377>`). This is not desirable behavior, as different peers could generate different random names which would not allow syncing.

The simplest solution, and the officially recommended one is to, when calling `AddChild`/`AddSibling`, set the `forceReadableName` parameter to true - this will force the names of duplicate nodes to simply increment a number at the end of the name.
**This is not a robust enough solution** for a few cases, especially when more than one peer is able to spawn things.

**Instead, there's a standard solution** for our game, which is using `Room.Instance.GenerateUniqueObjectName(string type)`.
This will create a name with this format:
`{type} [{peerId}_{index}]`
where...
* `{type}` is whatever you pass as the type parameter ("Object" by default)
* `{peerId}` is the Peer ID of the client that is calling this method, in hexadecimal.
* `{index}` is the number of times this method has been called by this peer before.

For example, calling `GenerateUniqueObjectName("Enemy")` on a peer other than the host could result in a node name like:
`Enemy [5A3FAED9_7]`. Meaning "An enemy object created by peer 1514122969, which is the 8th object that peer has created"

Having claimed a name for your node, **make sure to include that name in an RPC call** to replicate that object in other peers. It is also good practice to set the name of the node *before* adding it to the tree.

This process guarantees that every object created by any peer will use a consistent name across all peers.

> Tip: The `UniqueObjectName` ValueSource resource uses this method to generate a name. Using this in conjunction with a `MethodCaller` node and replicating the name as a method parameter is a safe way to spawn synchronized objects.
{.is-info}

### RPC Compatibility
Due to the way RPCs are handled internally by Godot, they will not work at all if the two clients are on different versions of the game, if an RPC method was added/removed between versions. You'll likely need to implement a game version check using means other than RPCs, preferably before you first release your game. I recommend looking into [the "auth" properties and methods in SceneMultiplayer](https://docs.godotengine.org/en/stable/classes/class_scenemultiplayer.html) to verify that peers are on compatible game versions before formally establishing the connection.

Alternatively, if you're using Steam APIs for lobby discoverability, you can include the game version in the Steam lobby metadata to filter lobbies on incompatible versions, though ideally you'd also have a second layer of validation not reliant on Steam.

# GDF-Godot Networking Features

## Room
Information about the Room, Peers and Players is handled by a custom `Room` singleton node class. GDF-Godot provides an abstract `Room` class you can extend to provide the GDF-Godot framework data about your room.

### Connection Info
You must override the following Room properties:
* `int PeerId (get)` Should return the Peer ID corresponding to the local peer. This can most likely be `Multiplayer.GetUniqueId()`.

The base class also provides some utility properties:
* `bool IsOnline (get)` Returns whether the room is online, meaning it enables communication over a network. In practice, this checks if the MultiplayerPeer of the tree is anything other than an `OfflineMultiplayerPeer`.
* `bool IsHost (get)` Returns whether the local peer is acting as the host (or offline). 

### List of connected peers
You must override `List<int> GetAllPeerIds()` to return a list of all connected Peer IDs, including oneself and the host. `Multiplayer.GetPeers()` is your friend here, though remember to include the local peer ID, which the built-in method does not. Also, please ensure your list of peers is ordered consistently across peers (`GetPeers()` does not guarantee this) -- perhaps sort the IDs if possible.

Using this method, the base class provides methods for requesting information about connected peers:
* `bool HasPeer(int peerId)`: Returns whether the given peer ID is valid and is connected to the current room.

### List of connected players
You must override `List<int> GetAllPlayerInfo()` to return a list of PlayerInfo structs corresponding to all connected players. Also, please ensure your list of players is ordered consistently across peers -- the order corresponds to a "player index" which may be useful to your game.

Using this method, the base class provides properties and methods for requesting information about connected players:
* `TotalPlayerCount : int (get)` Returns the number of connected players in the room, from all peers.
* `LocalPlayerCount : int (get)` Returns the number of connected players in the room, from the local client/peer.
* `IsSpectating : bool (get)` Returns true if and only if the local client has no own players.
* `PlayerInfo? GetPlayerInfo(int playerId)` Retrieves PlayerInfo for a specific player ID, if it exists. If no such player is found, returns null.
* `bool TryGetPlayerInfo(int playerId, out PlayerInfo playerInfo)` Tries to retrieve PlayerInfo for a specific player ID. If it exists, writes their info back to the `playerInfo` out param and returns true. If no such player is found, returns false.
* `bool HasPlayer(int playerId)` Returns whether the given player ID is valid and is connected to the current room.
* `int GetPlayerIndex(int playerId)` Returns the index for a particular player ID, if it exists (this is, the index it occurs at in the list returned by `GetAllPlayerInfo()`). Returns -1 for player IDs that aren't connected.
* `int GetFirstLocalPlayerId()` Returns the player ID of the first player corresponding to the local client. Returns -1 if the local client is spectating (has no players).
* `int GetOnlyLocalPlayerId()` If the local client has exactly one player, returns their player ID. If the local client has no players, or more than 1 player, returns -1.
* `int GetPlayerCountForPeer(int peerId)` Returns the number of players owned by the given peer ID. Returns 0 for invalid peer IDs.

#### PlayerInfo
PlayerInfo is a struct representing a single player, and it is typically expected to never change for as long as the player remains connected (so no live gameplay data is stored here). The only exception may be IndexInClient if the player decides to reorder their controllers.
The format is as described below:
* `PlayerId : int` A unique ID to identify this player from others. If you have to keep some kind of reference to a player within a node or other data structure, use this number.
Please do not attempt to derive any meaning from this value - only use it as an opaque identifier. I strongly recommend implementing this as a random positive integer. If you want to know, for example, if the player is "player one", use the `PlayerIndex` getter property.
* `PeerId : int` The Peer ID from which this player is playing. A player character corresponding to this player will typically have its authority set to this value.
* `IndexInClient : int` This is the index of the player within the client they're playing from. So for example, if two players are playing on the same client, their `IndexInClient` will be 0 and 1 respectively, regardless of other players from other peers.
This is particularly useful, for instance, to distribute controller inputs among players on the same game client.

Getters:
* `PlayerIndex : int (get)` Returns the position of this player in the player list, starting at 0. This could change if a player disconnects. If you want a way to uniquely identify players even when the player list changes, use `PlayerId`.
* `IsLocal : bool (get)` Whether this player is playing from the local client. i.e. `PeerId` matches `Multiplayer.GetUniqueId()`

### Signals
Please ensure you emit the following signals whenever appropriate:
* `PeerConnected(int peerId)`: Fired on all peers whenever a peer connects to the room*.

  `PeerDisconnected(int peerId)`: Fired on all peers whenever a peer disconnects from the room*.

  \* More specifically, these signals must be fired any time a peer connection/disconnection would cause the list of peers returned by `GetAllPeerIds()` to change and return a different set of peers: PeerConnected for added entries, and PeerDisconnected for removed entries. As such, these signals should also run whenever the local client is disconnected and returns to an offline instance, "disconnecting" all non-host peer IDs and keeping only the host (1) peer ID which the local peer will now assume.

* `PlayerJoined(int playerId)`: Fired on all peers whenever a player joins the room*.

  `PlayerLeft(int playerId)`: Fired on all peers whenever a player leaves from the room*.

  \* More specifically, these signals must be fired any time an event would cause the list of players returned by `GetAllPlayerInfo()` to change and return a different set of player IDs: PlayerJoined for added entries, and PlayerLeft for removed entries. As such, these signals should also run whenever the local client is disconnected and returns to a singleplayer instance.

### Object Names
`ClaimNewObjectName(string label = null) : string` will return a unique name to represent an object spawned by this peer. Use this to name nodes that this peer will spawn and replicate in other peers.

## GdfRpc

Another custom class available for our use is `GdfRpc`. This provides a wrapper for RPC calls that gets around some of the limitations of vanilla RPCs. These are the main differences:

* If the node does not exist on the receiving peer, it fails silently rather than printing an error in the console. This is desirable in a lot of different cases, since it's not always reasonable to expect the node hierarchy to be up to date at all times in all clients.
* Nodes are allowed in RPC calls, as long as they exist in the scene tree. They get converted into a node path before sending, and gets retrieved as a node on the receiving client before calling the method.
* Method calls are limited to 16 parameters.

### Setup
To set up GdfRpc in your project, simply add an instance of a `GdfRpcSystem` node in an autoloaded scene.

### Syntax
The syntax for sending a GdfRpc is fairly similar to vanilla RPCs. `Rpc` and `RpcId` calls are replaced with `GdfRpc` and `GdfRpcId` (as an extension method, so you do need to prefix them with `this.` when calling from the same node), and the `[Rpc]` attribute is replaced with a new `[GdfRpc]` attribute.

The `[GdfRpc]` attribute is slightly different to the `[Rpc]` attribute. Properties like `CallLocal` and `Mode` are still present and act the same as by default, but the `TransferChannel` and `TransferMode` properties have been changed to a `ChannelPresetName`. Channel presets are configured statically by changing `GdfConstants.cs` in the GDF-Godot addon code. Inside the RpcChannels class, you can define different named presets, each as a combination of a Channel int and a TransferMode value.

```CS
// GdfConstants.cs
public static class RpcChannels
{
    public static readonly RpcChannelPreset Default = new(GdfConstants.DefaultRpcTransferChannel);
    public static readonly RpcChannelPreset VisualSync = new(1, MultiplayerPeer.TransferModeEnum.UnreliableOrdered);
}
```

From the GdfRpc attributes you can directly reference the channel preset you want to use, and use its name via the `nameof()` operator. Example:
```CS
[GdfRpc(nameof(RpcChannels.VisualSync), CallLocal = false, Mode = MultiplayerApi.RpcMode.AnyPeer)]
private void ResyncRequested()
{
    // ...
}
```

Then on the call site, you must simply call it as you would an RPC, but with GdfRpc instead:
```CS
this.GdfRpc(MethodName.ResyncRequested);
// or
this.GdfRpcId(1, MethodName.ResyncRequested);
```

Do note that sending GdfRpcs this way does incur a slightly higher performance cost, as it has to process your parameters and wrap them in an array, and uses a couple more API calls than a regular RPC does. Just like with regular RPCs, but even more so for custom ones, please avoid sending RPCs every frame - it's best if you can sync things only when they change, or at worst every couple of seconds.
MultiplayerSynchronizer is always an option if you need continuous synchronization on anything.

## IResynchronizable
This is a fairly simple interface that you can implement in your nodes if you synchronize important data in them via RPCs, but want to guard against cases where the node might not exist in all clients whenever you make changes. This lets you do that by implementing a method to do "a full resync" of that node's data on demand.

It's designed to be implemented on a subclass of Node. Make your node class implement this interface, and do the following:
* Implement the `Resync(int peerId)` method. This will be called on the authority peer of this node, whenever there's a copy of this node in another client that's asking for a resync.
	You can do this via RPCs, to send the other peer all the info it needs to bring itself up to date. How exactly you sync it is up to you - you can even invoke multiple RPCs if you need to.
* Call the `RequestResync()` method (note, this is an extension method so it requires `this.`) whenever you need to trigger a full resync in non-authority copies of the node. I recommend calling this during the node's `_EnterTree`, `_Ready` callbacks.
	This method does nothing when called by the node's authority - only if not the authority, so you can omit the authority check before calling `RequestResync()`.


## PeerAwaiter
This is a fairly simple node with one function: wait until a certain number of peers have done something.
Here are the methods you can use to interact with it:
* `Start()`: If called on the authority of the node, will notify all of the peers that this node is now awaiting.
* `ConfirmSelf()`: If the node is awaiting, it will notify the authority that the current peer/client has been confirmed (calling this multiple times on the same peer will not count as multiple peers' confirmation)
* `RetractSelfConfirmation()`: If the node is awaiting, it will notify the authority that the current peer/client has been confirmed (calling this multiple times on the same peer will not count as multiple peers' confirmation)
* `IsCompleted : bool (get)`: Checks if the condition has been met.

Here are the properties:
* `Mode`: One of:
	* `AnyPeer`: Is considered completed as soon as any peer submits a confirmation.
  * `Majority`: Is considered completed when at least half of the connected peers has submitted a confirmation.
  * `AllPeers`: Is considered completed when all of the connected peers have submitted a confirmation.
  * `Host`: Is considered completed only when the host has submitted a confirmation.

When the conditions have been met and the PeerAwaiter is completed, it will emit the `Completed` signal on all peers.

The same node can be reused by calling `Start()`.

## PlayerAwaiter
Similar to PeerAwaiter, but for players.

This is a fairly simple node with one function: wait until a certain number of players have done something.
Here are the methods you can use to interact with it:
* `Start()`: If called on the authority of the node, will notify all of the peers that this node is now awaiting.
* `ConfirmPlayer(int playerId)`: If the node is awaiting, it will notify the authority that the player with the given ID has been confirmed (calling this multiple times for the same player will not count as multiple players' confirmation)
* `RetractPlayerConfirmation(int playerId)`: If the node is awaiting, it will notify the authority that the player with the given ID has been confirmed (calling this multiple times for the same player will not count as multiple players' confirmation)
* `IsCompleted : bool (get)`: Checks if the condition has been met.

Here are the properties:
* `Mode`: One of:
	* `AnyPlayer`: Is considered completed as soon as any player submits a confirmation.
  * `Majority`: Is considered completed when at least half of the connected players has submitted a confirmation.
  * `AllPlayers`: Is considered completed when all of the connected players have submitted a confirmation.

When the conditions have been met and the PlayerAwaiter is completed, it will emit the `Completed` signal on all peers.

The same node can be reused by calling `Start()`.

# Further Reading
* https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html
* https://godotengine.org/article/multiplayer-changes-godot-4-0-report-2/
* https://docs.godotengine.org/en/stable/classes/class_multiplayerapi.html
