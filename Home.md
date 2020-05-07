# Networking Home

The Director server handles incoming connections from Unity clients and collects sent data. This data is stored and then sent out to web clients connected to that Unity client's group

## Pages
* [Data Holders](https://github.com/Ben880/Director-Server/wiki/Data-Holders)
* [Routing](https://github.com/Ben880/Director-Server/wiki/Routing)
* [Unity Connection](https://github.com/Ben880/Director-Server/wiki/Unity-Connection)
* [Client Connection](https://github.com/Ben880/Director-Server/wiki/Client-Connection)

### UnityNetConfig.cs

Handles IP and port configuration for the `UnityConnection` class

### UnityClient.cs

Data structure to hold Unity ID and if the group associated with it is public