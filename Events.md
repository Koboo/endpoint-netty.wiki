
## Default Events

The event system is completely ``Consumer``-based. These are the default events:

* ``ChannelActionEvent``
  * server/client: channel change connection state
  * ChannelAction: ``CONNECT``, ``DISCONNECT``
  
* ``ChannelTimeoutEvent``
  * server/client: read-/write-timeout
  * Timeout: ``READ`` or ``WRITE``
  
* ``EndpointActionEvent``
  * server/client: Thrown if some action happens on the endpoint
  * EndpointAction: ``START``, ``STOP``, ``CLOSE`` (``RECONNECT`` only thrown by the client)
  
* ``ReceiveEvent``
  * server/client: receives packet from client/server
    
* ``ErrorEvent``
  * server/client: exception occurred (only is thrown by ``ErrorMode.EVENT``)

* ``LogEvent`` / ``DebugEvent``
  * server/client: something got logged
  
## Register Events
To register events, use the following instructions:
````java
EndpointBuilder builder = EndpointBuilder.builder()
        // Add more options by fluent calls
        .logging(false)
        .framing(true)
        .processing(true)
        .timeout(15, 0)
        // Register as much packets as you want.
        // But packetIds can only be registered once!    
        .registerPacket(1, TestRequest.class);

EndpointServer server = ServerBuilder.of(endpointBuilder, 54321);
server.start();

EndpointClient client = ClientBuilder.of(endpointBuilder, "localhost", 54321);
client.start();

client.registerEvent(ReceiveEvent.class, event -> {
    if(event.getTypeObject() instanceof TestRequest) {
        TestRequest request = event.getTypeObject();
    }
});

// See example below
ReceiveListener listener = new ReceiveListener(server);

server.unregisterEvent(ReceiveEvent.class, listener);
````
Or create a separate class as event-listener:
````java
public class ReceiveListener implements Consumer<ReceiveEvent> {
    
    public ReceiveListener(Endpoint endpoint) {
        endpoint.registerEvent(ReceiveEvent.class, this);
    }
    
    @Override
    public void accept(ReceiveEvent event) {
        if(event.getTypeObject() instanceof TestRequest) {
            TestRequest request = event.getTypeObject();
        }
    }
    
}
````

## Unregister Events

Events can also be unregistered, but for this you need the instance of the listener:
````java

ReceiveListener listener = new ReceiveListener(server);

server.unregisterEvent(ReceiveEvent.class, listener);
````

## Create new Events

Create a new class and define the required fields as follows:
````java
public class TestEvent implements ConsumerEvent {

    private final String someString;
    private final int someInt;
  
    public TestEvent(String someString, int someInt) {
      this.someString = someString;
      this.someInt = someInt;
    }
  
    public String getSomeString() {
      return someString;
    }
  
    public int getSomeInt() {
      return someInt;
    }
}  
````

To fire an event, use the following method:
````java
TestEvent event = new TestEvent("abc", 123);

CompletableFuture<TestEvent> future = server.fireEvent(event);
````

You can also use the ``CompletableFuture<? extends ConsumerEvent>`` as a callback:
````java
TestEvent event = new TestEvent("abc", 123);

CompletableFuture<TestEvent> future = server.fireEvent(event);

future.whenComplete((event, error) -> {
    // Do something, after event got processed.
});
````