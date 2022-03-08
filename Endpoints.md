## What are Endpoints?

Endpoints are any client or server. When endpoints are referred to in this documentation, it means the client and the server.

## What is the EndpointBuilder
``EndpointBuilder`` passes options to endpoints. To create a new instance:

```java
EndpointBuilder builder = EndpointBuilder.builder()
        // Add more options by fluent calls
        .logging(false)
        .framing(true)
        .processing(true)
        .timeout(15, 0);
```

#### Options:
* ``logging(boolean value)`` 
    * enables/disables built-in ``LoggingHandler.class`` of netty (helpful for debugging)
    * default: ``false`` (disabled)
* ``framing(boolean value)``
    * enables/disables built-in packet-framing codec of netty 
    * default: ``true`` (enabled)
* ``processing(boolean value)``
    * enables/disables asynchronous packet-processing by usage of ``EventExecutorGroup``
    * default: ``true`` (enabled)
* ``compression(Compression compression)``
    * Compressions: ``GZIP``, ``ZLIB``, ``SNAPPY`` and ``NONE``
    * default: ``Compression.NONE``
* ``errorMode(ErrorMode errorMode)``
    * ErrorModes: ``SILENT``, ``STACK_TRACE``, ``EVENT``
    * default: ``ErrorMode.STACK_TRACE``
* ``autoReconnect(int seconds)``
    * automatic reconnect after ``int seconds``
    * default: ``-1`` (disabled)
    * ``-1`` to disable reconnect (or use ``builder.disableReconnect()``)
* ``useUDS(boolean value)``
    * default: ``true`` (enabled)
    * default-path: ``tmp/endpoint-netty-uds.sock``
    * ``UDS`` stands for ``UnixDomainSocket`` 
    * Try to bind a separate server-socket as UDS
    * Try to connect the client-socket to the UDS
* ``password(String password)``
    * Automatic encryption
    * Algorithms: ``AES-128`` and ``SHA-256``
    * default: ``null`` (disabled)

#### Timeout options:

What does mean ``ReadTimeout`` and ``WriteTimeout``?

If after the time (``writeTimeout`` in seconds) no object has been transferred 
from the client to the server, a WriteTimeout is thrown.

If after the time (``readTimeout`` in seconds) no object has been transferred 
from the server to the client, a ReadTimeout is thrown.

* ``timeout(int writeTimeout, int readTimeout)``
    * default: disabled (write-timeout: ``15``, read-timeout: ``0``) 
    * ``0`` = disabled
* ``disableTimeouts()``
    * disable usage of ``IdleStateHandler`` and timeout-events 

Default behaviour:
* ``WriteTimeout``
    * default: ``int 1`` is sent after timeout to keep alive the channel if no further listener is registered.
* ``ReadTimeout``
    * default: no action

## How to build the Endpoints:

To build the ``EndpointServer`` or ``EndpointClient``:
```java
EndpointBuilder builder = EndpointBuilder.builder()
        // Add more options by fluent calls
        .logging(false)
        .framing(true)
        .processing(true)
        .timeout(15, 0);

EndpointClient client = ClientBuilder.of(builder, String host, int port);

EndpointServer server = ServerBuilder.of(builder, int port);
```
    
## How to start the Endpoints

To start the ``EndpointServer`` or ``EndpointClient`` call ``start()``. 

```java
EndpointBuilder builder = EndpointBuilder.builder()
        // Add more options by fluent calls
        .logging(false)
        .framing(true)
        .processing(true)
        .timeout(15, 0);

EndpointServer server = ServerBuilder.of(endpointBuilder, 54321);
server.start();

EndpointClient client = ClientBuilder.of(endpointBuilder, "localhost", 54321);
client.start();
```

## Reconnecting with EndpointClient

If you want to reconnect a ``EndpointClient``, do this:

* Initial connect the client
```java
EndpointClient client = new EndpointClient(endpointBuilder, "localhost", 54321);
client.start(); 
```
* Close/disconnect the client (do not call ``stop()``)
```java
client.close();
```

* (optional) Change address
```java
client.setAddress("localhost", 12345);
```
* Start again
```java
client.start();
```

If you call ``client.stop()``, all events get unregistered.

## How to use FluentEndpoints

To enable a quick and easy integration into existing source codes,
there are the so-called ``FluentEndpoints``. The following possibilities are available:
````java

EndpointBuilder builder = EndpointBuilder.builder();

server = ServerBuilder.fluentOf(builder)
        .changePort(54321)
        .onConnect(channel -> System.out.println("Server connected! " + channel.toString()))
        .onDisconnect(channel -> System.out.println("Server disconnected! " + channel.toString()))
        .onStart(() -> System.out.println("Server started!"))
        .onStop(() -> System.out.println("Server stopped!"))
        .onPacket(TestRequest.class, (channel, packet) -> System.out.println("Server received! " + channel.toString() + "/" + packet.toString()))
        .bind();

client = ClientBuilder.fluentOf(builder)
        .changeAddress("localhost", 54321)
        .onConnect(() -> System.out.println("Client connected!"))
        .onDisconnect(() -> System.out.println("Client disconnected!"))
        .onStart(() -> System.out.println("Client started!"))
        .onStop(() -> System.out.println("Client stopped!"))
        .onError((clazz, throwable) -> System.out.println("Client error: " + clazz.getSimpleName() + "/" + throwable.getClass().getSimpleName()))
        .onPacket(TestRequest.class, packet -> System.out.println("Client received! " + packet.toString()))
        .connect();
````
The two ``FluentEndpoints`` are an extension of the regular ``EndpointClient`` and ``EndpointServer``.
Therefore they inherit all methods and functions
