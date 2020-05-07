## Data Holders

These classes, located in `DirectorServer/Unity/Data`, hold data for use by other logic or web clients

**Shared Methods:**
* `void changeClientID(string oldS, string newS)`
* `void addClient(string group)` 
* `void removeClient(string group)` 

### CommandBuffer.cs

Holds a list of commands and their availability for each Unity client for use by web clients 
**Methods:**
* `string getFirstCommand(string group)`
* `void addCommand(string group, string command)`
* `bool containsCommand(string group)`

### CommandHolder.cs

Holds a list of commands to execute for each unity client, commands added by web clients
**Methods:**
* `void updateCommand(string group, string command, bool enabled)`
* `string getEnabledCommands(string group)`
* `getCommandEnabled(string group, string command)`

### UnityClientList.cs

Holds a list of all unity clients and their settings, to generate unique names and  to display available unity clients to web clients
**Does not contain:** - `addClient()` 
**Methods:**
* `string registerClient(string clientName)` takes place of `addClient()` instead generates unique id and returns it
* `void setClientPublic(string group, bool b)`
* `bool getClientPublic(string group)`
* `string getClientList()`
* `bool clientExists(string group)`

### UnityDataHolder.cs

Holds a list of data for each unity client for use by web clients
**Methods:**
* `string getData(string group)`
* `void setString(string group, string data)`

