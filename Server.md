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

## Waterfall, BungeeCord, and Velocity

We are excited to announce that since v0.3.0-beta, our integrated server now seamlessly supports deployment on Waterfall, BungeeCord, and Velocity, offering a host of advantages for your Minecraft plugin development.

### Advantages of Integration

- **Seamless Execution:** Embedding the server within the plugin ensures seamless execution without the need for an external process. This reduces complexity and minimizes potential points of failure, leading to a smoother and more reliable user experience.

- **Resource Optimization:** By integrating the server, you can optimize resource allocation, avoiding the overhead of managing multiple processes. This efficient utilization of resources results in improved performance and enhanced overall server stability.

- **Simplified Distribution:** Packaging the integrated server directly into the plugin facilitates easier distribution and installation for end-users. With a single plugin, users can effortlessly deploy and manage the server alongside your custom functionalities, promoting a hassle-free and user-friendly experience.

- **Enhanced Compatibility:** The integration fosters seamless compatibility with the hosting proxy, enabling your plugin to seamlessly interact with the server environment. This ensures a cohesive and integrated user experience, fostering a more immersive and engaging gameplay environment.

### Getting Started
1. **Download The Plugin:** Grab the latest version of the plugin for your desired proxy from the [Releases section](https://github.com/SteveOberst/jRPC/releases). 
2. **Install it on the proxy:** Simply drag-and-drop the jar file into the proxy's 'plugins' folder.
3. **Configuration:** Configure the plugin to fit your needs.
4. **Run the server on your proxy:** Just boot up your proxy as you normally would. That's it, the server should now be running on your minecraft proxy.