
# Packets

## How to create Packets
This is a sample ``EndpointPacket`` with a ``String``, a ``long``, and a ``byte[]`` as attributes.
Each attribute of a ``EndpointPacket`` must be written/read independently to/from the ``ByteBuf``.
````java
public class TestRequest implements EndpointPacket {

    String testString;
    long testLong;
    byte[] testBytes;

    public String getTestString() {
        return testString;
    }

    public TestRequest setTestString(String testString) {
        this.testString = testString;
        return this;
    }

    public long getTestLong() {
        return testLong;
    }

    public TestRequest setTestLong(long testLong) {
        this.testLong = testLong;
        return this;
    }

    public byte[] getTestBytes() {
        return testBytes;
    }

    public TestRequest setTestBytes(byte[] testBytes) {
        this.testBytes = testBytes;
        return this;
    }

    @Override
    public void read(ByteBuf byteBuf) {
        this.testString = BufUtils.readString(byteBuf);
        this.testLong = BufUtils.readVarLong(byteBuf);
        this.testBytes = BufUtils.readArray(byteBuf);
    }

    @Override
    public void write(ByteBuf byteBuf) {
        BufUtils.writeString(testString, byteBuf);
        BufUtils.writeVarLong(testLong, byteBuf);
        BufUtils.writeArray(testBytes, byteBuf);
    }
}
````

# How to send Packets
To register a ``EndpointPacket``, you need a ``Supplier<? extends EndpointPacket>`` of the specific ``EndpointPacket`` so
that EndpointNetty can initialize new instances.
````java
EndpointBuilder builder = EndpointBuilder.builder()
    // Add more options by fluent calls
    .logging(false)
    .framing(true)
    .processing(true)
    .timeout(15, 0)
    // Register as much packets as you want.
    // But packetIds can only be registered once!    
    .registerPacket(1, TestRequest::new) 
    .registerPacket(2, new Supplier<TestRequest>() {
            @Override
            public TestRequest get() {
                return new TestRequest();
            }
    })
    .registerPacket(3, TestRequest.class); // REQUIRES EMPTY CONSTRUCTOR

EndpointServer server = ServerBuilder.of(endpointBuilder, 54321);
server.start();

EndpointClient client = ClientBuilder.of(endpointBuilder, "localhost", 54321);
client.start();

// Create a new instance of the packet and set the attributes
TestRequest request = new TestRequest()
        .setTestString(/* Any string here */)
        .setTestLong(/* Any long here */)
        .setTestBytes(/* Any byte[] here */);

// Packet sending by client
// Send the packet and do something with the ChannelFuture
ChannelFuture future = client.send(request);

// Send the packet and ignore result.
client.sendAndForget(request);


// Packet sending by server
// Send the packet and do something with the ChannelFuture
ChannelFuture future = server.send(channel, request);

// Send the packet and ignore result.
server.sendAndForget(channel, request);

// Send the packet and do something with the ChannelFuture
Map<String, ChannelFuture> futureMap = server.broadcast(request);

// Send the packet to each connected client and ignore result.
server.broadcastAndForget(request);
````