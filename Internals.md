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