# Gradle dependency
To add the project as gradle dependency, you need to reference it in your dependencies as follows:
```groovy
dependencies {
    // For native Java applications
    implementation 'com.github.SteveOberst.jRPC:client:<version>'
}
```
Current version: <>

In your repositories:
```groovy
repositories {
    maven { url('https://jitpack.io') }   
}
```

# Getting Started
To get started you should instantiate JRPCClient and call the open(); method in your startup code
```java
public class Main {
    public static void main(String[] args) {
        JRPCClient client = new JRPCClient();
        client.open();
    }
}
```
This will do two things, first it will create a configuration file in the current running directory,
if you want to manually override the data folder you can do that by passing it as parameter into the
constructor. Second it will attempt to open a connection to the server on the port specified in the config.yml.
```
JRPCClient client = new JRPCClient(String dataFolder, boolean setUncaughtExceptionHandler);
```

# Configuring
On first launch, a configuration file will be created in the data folder. 
```yaml
# Authors: SteveOberst
# GitHub: https://github.com/SteveOberst/

# The output level of the logger
log-level: ALL

# The Clients unique identifier. Requires no specific format, it should just be unique between all connected clients.
unique-id: <randomly-generated>

# This value defines the type of server in the network.
# It's used for load-balancing between clients and to group up multiple client instances
# in order to cherry-pick message targets.
type: client

# Authentication token used to authenticate with the server
authentication-token: <randomly-generated>

# IP-Address the server is running on
server-address: localhost

# Port the server is running on
server-port: 2777

# Whether the client will accept messages from a source with a different version number
allow-version-mismatch: false

# Whether to try and continue if no handshake information have been received from the server
ignore-handshake-result: false

# If set to true, the client will schedule a reconnect if the connection to the server has been lost
auto-reconnect: true

# The interval in which the client will attempt to reconnect
reconnect-interval: 30

# Whether to queue messages if the socket is currently closed
queue-messages: true

# How long messages will be queued for. Set to -1 to queue until connection has been re-established.
queued-message-timeout: 30

# The amount of time the client will wait for a response of the other side in ms.
# This is solely a default value and may be overridden within the code.
conversation-time-out: 1000
```
Most notably, you need to set the ```authentication-token``` to the one in your servers config file. On creation
of the config file, the ```unique-id``` will be set to a random UUID value, you can go ahead and change it to something
more humanly readable as it doesn't require a specific format. If you have different types of clients you should
also specify a type in order to group clients as this will be relevant for load balancing and message target
selection.

If you're done configuring the client and everything went well, you should see something like this in your console
```
[19:11:07] [Server thread/INFO] [JRPCClient] Opening socket...
[19:11:07] [Server thread/INFO] [JRPCClient] Attempting to connect to localhost:2777
[19:11:07] [Server thread/INFO] [JRPCClient] Successfully opened connection..
[19:11:07] [Server thread/INFO] [JRPCClient] Attempting to handshake server localhost:2777. [Auth Token: 3e9cdaa8-0f53-4f28******************]
[19:11:07] [Server thread/INFO] [JRPCClientChannelHandler] Awaiting handshake response...
[19:11:07] [nioEventLoopGroup-2-1/INFO] [JRPCClientHandshakeHandler] Successfully authenticated with the server.
```

You can now go ahead and start publishing messages to other clients. For more information visit the 
[Sending and Receiving data](https://github.com/SteveOberst/jRPC/wiki/Client#sending-and-receiving-data) page.

# Sending and Receiving Data
You have finally configured the client and successfully opened a connection, and now you want
to know how to actually send and receive data? Then this article is for you.

## Client initialization
The framework comes with a ```DefaultMessageProcessor``` that is supposed to handle raw data and
allow for messages to be processed by handlers without having to think about (de-)serialization of the
data and error checking. You can also register your own```RawDataReceiver<T>```, however, I wouldn't
recommend on doing so unless you want to override the default processors basic logic. To register the
default message processor you can simply instantiate the class and pass it to the client:
```java
public class MyRPCHandler {
    // Keep an instance to this class as we need it later to register handlers
    // and interact with the data that is being received
    private DefaultMessageProcessor processor;
    
    // initialization...
    
    private void configure(final JRPCClient client) {
        this.processor = new DefaultMessageProcessor();
        client.registerMessageReceiver(processor);
    }
}
```
That's it. The DefaultMessageProcessor will now receive data that is being received and pass it
to it's registered handlers.

## Message Handlers
In order to actually process data, we need to register message handlers that handle incoming requests
and _respond_ accordingly. Why exactly we should respond to every request is talked about in the
[Request-Response-Model article](./Request-Response-Model.md).

First we should create a conversation class that defines our request, response and
the handler according to the Request-Response-Model.

```java
public class PingConversation {
    @AllArgsConstructor
    public static class Request extends Packet {
        public String message;
    }

    @AllArgsConstructor
    public static class Response extends Packet {
        public Request request;
        public String message;
    }
    
    public static class Handler implements MessageHandler<Request> {

        @Override
        public void onReceive(@NonNull MessageContext<Request> context) {
            context.replyDirectly(new Response(request, "Hello there!"));
        }

        @Override
        public boolean shouldAccept(@NonNull Packet packet) {
            return packet instanceof Request;
        }
    }
}
```

And then register the handler in our initialization code:
```java
public class MyRPCHandler {
    private DefaultMessageProcessor processor;
    
    public void initialize() {
        // initialize...
        registerHandlers();
    }
    
    public void registerHandlers() {
        processor.registerHandler(new PingConversation.PingConversationHandler());
    }
}
```

Now when a request from another client is being received, it should receive a response from our client 
accordingly.
```java
public class MyClass {
    public void sendData(final JRPCClient client, final Message.TargetType targetType, final String target) {
        client.write(new PingConversation.Request("Hello"), new MessageTarget(targetType, target), PingConversation.Response.class)
                .onResponse((request, context) -> {
                    System.out.printf("The client has responded with: '%s'", context.response.message);
                })
                .onTimeout((request, responses) -> {
                    System.out.printf("The request has timed out. %d Response(s) have been received. \n", responses.size());
                })
                .onExcept((throwable, errorInformationHolder) -> {
                    System.out.printf("An error occurred: %s", errorInformationHolder.getErrorDescription());
                }).overrideHandlers();
    }
}
```

If everything went well, this code should produce some output like
```
The client has responded with: 'Hello there!'
```

# Request-Response-Model
So why exactly should we respond to every request, even if we're just sending some set-and-forget
data? This is what I'll talk about in this article.

## First things first
First off, we're not exactly following the controversial Request-Response model as you might know
it from the http protocol as we're not exactly 'waiting' for the response. The framework is based around
NIO, and we do not want any waiting time on our threads. Under the hood conversations are being kept track
of by a 64-bit integer value that makes every conversation unique. When incoming data is received,
the framework checks if there is a conversation awaiting the incoming data (so, the response),
which will then lead to a callback being invoked.

## The Idea
For every data we send out, we want an approval that our data has arrived and that it has been
processed correctly. Not doing this would mean that we could never be sure that there was no error
on the other side and that the operation has succeeded. Therefor we want an approval from the other
side after every request, to verify that the task has been completed successfully.

## Example
According to this model, this would be one way to implement models for conversations in your application.
```java
public class MyConversation {
    
    @AllArgsConstructor
    public static class Request {
        public byte[] myData;
    }
    
    @AllArgsConstructor
    public static class Response {
        public Request request;
        public boolean operationSucceeded;
    }
    
    public static class Handler implements MessageHandler<Request> {
        @Override
        public void onReceive(final @NonNull MessageContext<Request> context) {
            // process data...
            context.replyDirectly(new Response(request, true));
        }

        @Override
        public boolean shouldAccept(final @NonNull Packet packet) {
            return packet instanceof Request;
        }
    }
}
```

## Do I have to stick to this convention?
The short answer is no, you don't. 

As with any other convention it is just a guideline, something you _should_ do and nothing you're forced to do.

Although the framework is designed around this model and I would highly 
suggest doing so. We always want to be aware of the state of our request and whether the data has
arrived and has been processed correctly. This way we can handle edge cases better, and it just overall
makes the application less error-prone.
