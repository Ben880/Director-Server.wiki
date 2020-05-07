## Web Client Connections

Web clients are handled by SignalR and Razor Pages. Upon connecting to the server are sent to the `Index.cshtml` page. Where basic HTML is served along with the needed javascript files. The 

### signalr.js

Handles behind the scene connection methods to the server and to the MessageHub.

### messages.js

Handles transferring of data to and from the web client and the MessageHub

### MessageHub.cs

Handles incoming methods from web clients and returns needed data.

### ClientInfo.cs

Handle web client info, keeps a list of web client ids and what Unity client/group they are connected to
