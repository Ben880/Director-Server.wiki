# Unity Connection

The server listens for TCP Unity connections on LocalHost on port 8052 by default (see UnityNetConfig.cs). The server accepts connections and then begins listening for Protobufs over the TCP connection. 

**New Connection:** when a Unity client connects a SocketHandler is created on a new thread for that client. The SocketHandler calls `ProtoRouter.clientConnected()` where a sequentially generated ID is assigned to the client which is then propagated to routes then data holders to create data for that ID. If/When the Unity client sends a UnitySettings Protobuf it is routed to `UnityClientListRoute.cs` where it appends numbers to ensure the name is unique and then calls `ProtoRouter.clientChangedName()` to propagate the change to the routes and data holders and finally sends a Protobuf back to the Unity client with its unique name.

**End connection:** similarly to when a connection is created, when a connection ends `ProtoRouter.clientEndConnection()` is called which calls all the routes `end()` function which handles removing of data structures for that Unity Client.

## UnityConnection.cs

Handles new connections to Unity clients and registering routes with the `ProtoRouter`. Cretes a `SocketHandler` and a thread that runs on `SocketHandler.HandleConnection()`. This class runs on its own thread and is created by `Program.cs`

## SocketHandler.cs

Handles a connection to a single Unity client. Runs `HandleConnection()` on its own thread that receives data from the Unity client. Also can send a DataWrapper to the Unity client using `sendToServer`.