The [initial project](https://github.com/EsotericSoftware/kryonetty) was
developed by [EsotericSoftware](https://github.com/EsotericSoftware) and was an implementation of Kryo in Netty 3.
Since [KryoNetty](https://github.com/EsotericSoftware/kryonetty) did not work with [Netty 4](https://netty.io), 
I ported to it and created a [fork](https://github.com/Koboo/kryonetty) to make my own customizations.
During the porting I already made some changes to achieve my set requirements. Since I put a big 
focus on performance in the later development, the serialization by [Kryo](https://github.com/EsotericSoftware/kryo) was removed.

I've decided to release a "customized version" and now this project is
called **EndpointNetty**. The biggest difference between **EndpointNetty** and **KryoNetty** is: [Manual Packet-Encoding](#how-to-create-packets) instead of [Automatic serialization by Kryo](https://github.com/EsotericSoftware/kryo).