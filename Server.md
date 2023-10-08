The Framework relies on it's integrated server to deploy messages across the network. 
You can download it in the release section, and you can simply run it from the command line using
java -jar jrpc-server.jar. Note that it was compiled with java 17. This will create a 'config' folder
containing the servers configuration file which will look as follows:
```yaml
# Authors: SteveOberst
# GitHub: https://github.com/SteveOberst/

# The output level of the logger
log-level: INFO

# The servers unique id in the network
server-id: 2ef6c3bf-eaac-438a-bd81-2745ff396c06

# Authentication token required for clients in order to authenticate with the server
authentication-token: <randomly-generated>

# Port the server will be running on
port: 2777

# Whether the server will accept messages sent from a client with a different version number
allow-version-mismatch: false

# Whether a client can send a message to themselves
allow-self-forward: false
```
First things first, you will need the authentication token in order to authenticate with the server.
The client will create its own 'config' directory on first launch where you will need to enter the 
authentication-token that's specified in the server's config file.