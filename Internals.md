# Let's talk about Internals!
What happens after calling a write operation through the client? How are messages serialized and transfered over the network? I will try to answer these questions and more in this article.

# Serialization
Let's take a look at serialization first. Messages are transmitted as binary data. However, we're not directly converting objects to binary data, instead
they're first serialized by Gson, into a json string which is then converted into binary data and transfered through the network. Let's take a look at the message encoder:
```java
public abstract class JRPCMessageEncoder extends MessageToByteEncoder<JRPCMessage> {

    @Override
    protected void encode(final ChannelHandlerContext context, final JRPCMessage message, ByteBuf out) throws Exception {
        final byte[] data = PacketDataSerializer.serialize(message);
        out.writeInt(data.length).writeBytes(data);
    }

    protected abstract int getVersionNumber();
}

```
Inside the PacketDataSerializer:
```java
public class PacketDataSerializer {
    public static byte[] serialize(final Object toSerialize) {
        try {
            final Gson gson = CentralGson.PROTOCOL_INSTANCE.getGson();
            final String json = gson.toJson(toSerialize);
            return Base64.getEncoder().encode(json.getBytes(StandardCharsets.UTF_8));
        } catch(final Exception exception) {
            exception.printStackTrace();
        }
        return null;
    }
}
```

However, as you might have noticed by now, the message encoder is not directly serializing ``Packet``s, which our data classes inherit from, but instead takes ``JRPCMessage``s that are then serialized.

## Internal Messages
Internally, ``Packet``s are wrapped into ``JRPCMessage``s that act as some sort of header (they actually have a header themselves too) for the data being transmitted. They contain metadata about the packets sent from the client like the source, target and other data required by the server.

## The deserialization process
In order to further understand how the deserialization process works we need to take a look at the message decoder:
```java
public class JRPCMessageDecoder<T extends ProtocolInformationProvider & LogProvider> extends ByteToMessageDecoder {
    private final T provider;

    public JRPCMessageDecoder(final T provider) {
        this.provider = provider;
    }

    @Override
    protected void decode(final ChannelHandlerContext context, final ByteBuf in, final List<Object> out) {
        final int length = in.readableBytes();

        if(!(length > 0)) {
            provider.getLogger().fatal("Malformed packet received from {}. Closing connection.", context.channel().remoteAddress());
            context.close();
            return;
        }

        final byte[] data = new byte[length];
        in.readBytes(data);

        final HeaderData header = PacketDataSerializer.deserialize(data, HeaderData.class);
        if(header == null) {
            provider.getLogger().warn("Error whilst deserializing header. Closing connection to {}.", context.channel().remoteAddress());
            return;
        }

        final int versionNumber = header.getProtocolVersion();
        final ProtocolVersion version = ProtocolVersion.getByVersionNumber(versionNumber);
        if(version != provider.getProtocolVersion()) {
            final String message = "Message Protocol version mismatch whilst authenticating! Received: {} Current Version: {}";
            if(!provider.isAllowVersionMismatch()) {
                provider.getLogger().warn(message, version, provider.getProtocolVersion());
                in.resetReaderIndex();
                return;
            }else {
                provider.getLogger().debugFine(message, version, provider.getProtocolVersion());
            }
        }

        final JRPCMessage message;
        if(header.getMessageType() == MessageType.HANDSHAKE.getId()) {
            message = PacketDataSerializer.deserialize(data, JRPCClientHandshakeMessage.class);
        }else if (header.getMessageType() == MessageType.MESSAGE.getId()) {
            message = PacketDataSerializer.deserialize(data, JRPCMessage.class);
        }else {
            provider.getLogger().warn("Invalid message format.");
            return;
        }
        out.add(message);
    }
}
```
After validating the data and allocating a memory buffer, we first extract the ``HeaderData``, which contains very basic information about the protocol version and the message type, which is relevant for determining whether we're dealing with an actual message or a handshake.

Then, after some further validation logic, we finally deserialize the bytes back to the java object and pass it down the pipeline.

Further down the pipeline, in our channel handler, we have some very simple logic that passes the message to ``RawDataReceiver``s.

```java
public class JRPCClientChannelHandler extends SimpleChannelInboundHandler<JRPCMessage> {
    //...
    @Override
    public void channelRead0(final @NotNull ChannelHandlerContext context, final @NotNull JRPCMessage message) {
        client.publishMessage(message);
    }
}
```
Then, in the client the data receivers are called like this:
```java
public class JRPCClient implements DataFolderProvider, ProtocolInformationProvider, LogProvider, DataSource {
    //...
    public void publishMessage(final @NonNull JRPCMessage message) {
        for (final RawDataReceiver dataReceiver : dataReceivers) {
            try {
                dataReceiver.onReceive(message.source(), message.target(), message.targetType(), message.conversationId(), message.data());
            }catch(final Exception exception) {
                logger.fatal("Encountered error whilst publishing message to processor {}.", dataReceiver.getClass());
                logger.fatal(exception);
            }
        }
    }
}
```

But what happens from that point on? Well, that's up to the user of the framework. The framework provides the user with a ``DefaultMessageProcessor``, which _can_ be used to handle raw data. This isn't a must and the user is able to create their own implementations. 

However, as usually this won't be necessary, we'll take a look at what happens in the default implementation when data is received.
```java
public class DefaultMessageProcessor implements RawDataReceiver {

    private final Cache<Class<? extends MessageHandler<?>>, MessageHandler<?>> registeredMessageReceivers = CacheBuilder.newBuilder().build();
    private final JRPCClient client;

    /**
     * Instantiates a new DefaultMessageProcessor.
     *
     * @param client the client
     */
    public DefaultMessageProcessor(final @NonNull JRPCClient client) {
        this.client = client;
        populateDefaultHandlers();
    }

    /**
     * Receives incoming data, deserializes it back into it's java representation and passes it down to the handlers
     *
     * @param source          unique id of the client the messages originates from
     * @param target          the target of the message
     * @param targetType      the target type of the message
     * @param conversationUID the current conversation's id
     * @param data            the data received
     */
    @Override
    @SuppressWarnings("Unchecked")
    public void onReceive(final @NonNull String source,
                          final @NonNull String target,
                          final @NonNull Message.TargetType targetType,
                          final @NonNull ConversationUID conversationUID,
                          final byte[] data) {

        final JRPCClientChannelHandler netHandler = client.getNetHandler();
        final Packet packet = PacketDataSerializer.deserializePacket(data);
        if(packet == null) {
            client.getLogger().warn("Error whilst deserializing data from {} [Data Length: {}]", source, data.length);
            return;
        }

        client.getLogger().debugFiner("Received {} packet from {} [Conversation ID: {}] [Target: {}] [Target Type: {}]", packet.getClass(), source, conversationUID, target, targetType);
        final MessageContext<Packet> context = new MessageContext<>(client, packet, null, source, target, targetType, conversationUID);
        if(!source.equals(client.getSource()) /* nobody wants to talk to themselves, right?*/ && netHandler.isObserverPresent(conversationUID)) {
            final Conversation<Packet, Packet> conversation = netHandler.getObserver(conversationUID);

            @SuppressWarnings("all")
            final MessageContext<Packet> conversationContext = new MessageContext<>(client, conversation.getRequest(), packet, source, target, targetType, conversationUID);
            if(!conversation.isConcurrentResponseProcessing()) {
                // we don't expect more than one response, so we can unregister the conversation at this point
                netHandler.invalidateConversation(conversationUID);
            }

            // Have we received an error from the other end?
            if(packet instanceof ErrorInformationHolder errorPacket) {
                // If the provided cause is null we just assign a new instance of Exception
                final Throwable t = errorPacket.getCause() != null ? errorPacket.getCause() : new Exception();
                // call the error handler
                conversation.except(t, errorPacket);
                return;
            }

            if(packet.getClass() == conversation.getExpectedResponse()) {
                // notify handler of the received packet
                conversation.onResponse(conversationContext);
                client.getLogger().debugFinest("Invoking Conversation#onResponse for conversation id {}", conversationUID);
                // do not continue if overrideHandlers is true on the conversation
                if(conversation.shouldOverrideHandlers()) {
                    client.getLogger().debugFinest("Overriding handlers for conversation id {}", conversationUID);
                    return;
                }
            }else {
                client.getLogger().warn("Received invalid response. [Expected: {}] [Received: {}]", conversation.getExpectedResponse(), packet.getClass());
            }
        }

        for (final Map.Entry<Class<? extends MessageHandler<?>>, MessageHandler<?>> entry : registeredMessageReceivers.asMap().entrySet()) {
            final MessageHandler<Packet> handler = (MessageHandler<Packet>) entry.getValue();
            try {
                if(!handler.shouldAccept(packet)) continue;
                handler.onReceive(context);
            }catch(final Exception exception) {
                errorHandler.raiseException(handler, context, exception);
            }
        }
    }
    //...
}
``` 
Note that this is not the full code of the implementation, however, it is the part relevant to explain what is going on in here. First we finally deserialize the ``JRPCMessage``s payload to the packet that is later passed to the handlers. We then see if there are any conversations that are awaiting these data and pass it to it's handlers accordingly. If no conversation is awaiting the data (ergo we're receiving a request) or the overrideHandlers option in the Conversation isn't set to true, we then pass it to the handlers registered in our DefaultMessageProcessor.

# Packet Splitting
Internally, a length field and netty's [LengthFieldBasedFrameDecoder](https://netty.io/4.0/api/io/netty/handler/codec/LengthFieldBasedFrameDecoder.html) are used to split messages into frames or packets the framework can work with.

This decoder essentially reads the length of the incoming messages and uses this length information to split the messages into meaningful frames or packets. By utilizing the provided length information, it can accurately determine where one message ends and the next one begins. This ensures that the data is properly segmented and processed, allowing for efficient handling and interpretation of network communication.

In essence, the Netty LengthFieldBasedFrameDecoder plays a crucial role in the seamless and effective transfer of data in network applications, enhancing the reliability and performance of the communication process.

This piece of code resembles how it's registered in the pipeline:
```java
channel.pipeline().addLast("frame_decoder", new LengthFieldBasedFrameDecoder(Message.MAX_PACKET_LENGTH, 0, 4, 0, 4));
```
Here we take a 32 bit integer as length field, which we then strip off the message and pass the frame to the decoder.