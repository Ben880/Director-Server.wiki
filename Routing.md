# ProtoRouter

Handles routing protbufs to registered destinations. 

**Methods:**
* `void routeProtobuf(DataWrapper wrapper, string ID,  SocketHandler sh)` Handled by UnityConnection.cs
* `void registerRoute(DataWrapper.MsgOneofCase buffName, Routable routable)` 
* `void clientNameChange(string oldS, string newS)` gets unique id and calls `changeClientID()` on all routes. Handled by ClientInfoRout.cs
* `void clientEndConnection(string id)` calls `end()` on all routes, Handled by UnityConnection.cs
* `string clientConnected()` calls `newConnection()` on routes, Handled by UnityConnection.cs

**Register a Route:**
* Create a methoud that extends Routable (see below)
* call `ProtoRputer.registerRoute(protobufName, Routable);`
* `protobufName`: enumerated of protobufs in `DataWrapper`
* `Routable`: instance of a class that extends `Routable `

# Routes

## Routable.cs

Extendable class for sending a method to call with a protobuf and handling unity client info changes

**Methods:**
* `virtual void route(DataWrapper wrapper, string ID, SocketHandler sh)`
* `virtual void end(string id)` called when a Unity client disconnects. Used to remove data structures. 
* `virtual void changeClientID(string oldS, string newS)` called when a Unity client updates it's name. Name becomes a unique id
* `virtual void newConnection(string ID)` used to create new data structures when a Unity client connects

**Extended Classes:**
* `CommandBufferRoute` Route for getCommand protobuf gets command out of CommandBuffer
* `CommandHolderRoute` Route for commandChange protobuf updates CommandHolder
* `UnityClientListRoute` Route for unityInfo protobuf updates UnityClientList
* `UnityDataRoute` Route for datalist protobuf updates UnityDataHolder

