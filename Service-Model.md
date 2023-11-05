Since the v2.0.0-beta, this framework supports a service model for handling requests/responses. In this thread you'll learn how to get started with this framework's service model.

# Getting started with the Service Model
If you're intending to go with the service model, I would recommend to take a look at the [Service Model Example Bukkit Plugin](https://github.com/SteveOberst/jRPC/tree/master/example-plugin-services)

Using the service model we can just create a conversation model as usual.

```java
public class GetPlayerConversation {

    @AllArgsConstructor
    public static class Request extends Packet {
        public String player;
    }

    @AllArgsConstructor
    public static class Response extends Packet {
        public Request request;
        public boolean success;
        public PlayerDTO player;
    }
}
```

Here we use a DTO that serves as wrapper for transfering player data across the network. This class only extracts easily serializable data from the player wraps it for an easy data transfer.

```java
@Getter
public class PlayerDTO {

    private UUID uuid;
    private String name;

    private double health;
    private int foodLevel;
    private double walkSpeed;

    PlayerDTO(final Player player) {
        this.uuid = player.getUniqueId();
        this.name = player.getName();
        this.health = player.getHealth();
        this.foodLevel = player.getFoodLevel();
        this.walkSpeed = player.getWalkSpeed();
    }

    public Player getPlayer() {
        return Bukkit.getPlayer(uuid);
    }

    public static PlayerDTO fromPlayer(final Player player) {
        return new PlayerDTO(player);
    }

    @Override
    public String toString() {
        return "PlayerDTO{" +
                "uuid=" + uuid +
                ", name='" + name + '\'' +
                ", health=" + health +
                ", foodLevel=" + foodLevel +
                ", walkSpeed=" + walkSpeed +
                '}';
    }
}
```
But now to the interesting part, the service definition.

In order to handle requests we need to create a service implementation.

```java
public class PlayerNetworkService extends ServiceDefinition {
    private final JRPCClient client;

    public PlayerNetworkService(final JRPCClient client) {
        super(client);
        this.client = client;
    }

    @ProcedureImplementation
    public GetPlayerConversation.Response getPlayer(final GetPlayerConversation.Request request) {
        final Player player = Bukkit.getPlayer(request.player);
        if(player == null) {
            return new GetPlayerConversation.Response(request, false, null);
        }

        final PlayerDTO dto = PlayerDTO.fromPlayer(player);
        return new GetPlayerConversation.Response(request, true, dto);
    }
}
```

Note that a procedure can also return null in order to _not_ respond to the request at all. Incase the procedure invokes heavy I/O we can set the async parameter in the ``ProcedureImplementation`` annotation to true. This will deploy the load onto another thread, leaving netty's I/O thread with enough capacity to handle new incoming requests. Now, in order to register our service we can simply register it like any other ``MessageHandler``.

```java
messageProcessor.registerHandler(new PlayerNetworkService(service.getClient()));
```

## Procedure Types
since v0.3.1 the framework supports different types of procedures in the service model. Now, with the newest version you are no longer required to return a response when receiving a request in your procedure. Methods annotated with ``@ProcedureImplementation`` can now define a ``type()`` parameter in order to change the procedures type and it's behavior.

```java
public class PlayerNetworkService extends ServiceDefinition {
    private final JRPCClient client;
    private final Database<PlayerData> database;

    public PlayerNetworkService(final JRPCClient client, final Database<PlayerData> database) {
        super(client);
        this.client = client;
        this.database = database;
    }

    // set the type to CONSUMER to not return a response and set async to true in order to deploy I/O onto another thread
    @ProcedureImplementation(type = ProcedureTypes.CONSUMER, async = true)
    public void savePlayer(final SavePlayerRequest request) {
        final PlayerData data = request.playerData;
        database.save(data);
    }
}
``` 
If no type has been defined, the default type ``QUERY``, which requires returning a response will be used.