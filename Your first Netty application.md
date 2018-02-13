This chapter covers
* Setting up the development environment
* Writing an Echo server and client
* Building and testing the applications

<!-- more -->

## Setting up the development environment
1. Obtaining and installing the Java Development Kit
2. Downloading and installing an IDE
3. Downloading and installing Apache Maven
4. Configuring the toolset

## Netty client/server overview

Figure 2.1 presents a high-level view of the Echo client and server you’ll be writing.

![Figure 2.1 Echo client and server](https://github.com/mindawei/netty-in-action/wiki/images/00010/01.png "Figure 2.1 Echo client and server")

## Writing the Echo server
All Netty servers require the following:
* _At least one_ `ChannelHandler` — This component implements the server’s processing of data received from the client—its business logic.
* _Bootstrapping_ — This is the startup code that configures the server. At a minimum, it binds the server to the port on which it will listen for connection requests.

### ChannelHandlers and business logic
Your need to implement `interface ChannelInboundHandler`, which defines methods for acting on inbound events. This simple application will require only a few of these methods, so it will be sufficient to subclass `ChannelInboundHandlerAdapter`, which provides a default implementation of `ChannelInboundHandler`.

The following methods interest us:
* `channelRead()` — Called for each incoming message
* `channelReadComplete()` — Notifies the handler that the last call made to `channelRead()` was the last message in the current batch
* `exceptionCaught()` — Called if an exception is thrown during the read operation

![](https://github.com/mindawei/netty-in-action/wiki/images/00010/02.png)

>__What happens if an exception isn’t caught?__
Every `Channel` has an associated `ChannelPipeline`, which holds a chain of `ChannelHandler` instances. By default, a handler will forward the invocation of a handler method to the next one in the chain. Therefore, if `exceptionCaught()` is not implemented somewhere along the chain, exceptions received will travel to the end of the `ChannelPipeline` and will be logged. For this reason, your application should supply at least one `ChannelHandler` that implements `exceptionCaught()`. 

### Bootstrapping the server
The bootstrapping of the server involves the following:
* Bind to the port on which the server will listen for and accept incoming connection requests
* Configure `Channels` to notify an `EchoServerHandler` instance about inbound messages

![](https://github.com/mindawei/netty-in-action/wiki/images/00010/03.png)

These are the primary code components of the server:
* The `EchoServerHandler` implements the business logic.
* The `main()` method bootstraps the server.

The following steps are required in bootstrapping:
* Create a `ServerBootstrap` instance to bootstrap and bind the server.
* Create and assign an `NioEventLoopGroup` instance to handle event processing, such as accepting new connections and reading/writing data.
* Specify the local `InetSocketAddress` to which the server binds.
* Initialize each new `Channel` with an `EchoServerHandler` instance.
* Call `ServerBootstrap.bind()` to bind the server.

## Writing an Echo client
The Echo client will
1. Connect to the server
2. Send one or more messages
3. For each message, wait for and receive the same message back from the server
4. Close the connection

### Implementing the client logic with ChannelHandlers
Like the server, the client will have a `ChannelInboundHandler` to process the data. In this case, you’ll extend the class `SimpleChannelInboundHandler` to handle all the needed tasks, as shown in listing 2.3. This requires overriding the following methods:
* `channelActive()` — Called after the connection to the server is established
* `channelRead0()` — Called when a message is received from the server
* `exceptionCaught()` — Called if an exception is raised during processing

![](https://github.com/mindawei/netty-in-action/wiki/images/00010/04.png)

Note that the message sent by the server may be received in chunks. That is, if the server sends 5 bytes, there’s no guarantee that all 5 bytes will be received at once.

> __SimpleChannelInboundHandler vs. ChannelInboundHandler__
Two factors: how the business logic processes messages and how Netty manages resources.<br>
In the client, when `channelRead0()` completes, you have the incoming message and you’re done with it. When the method returns, `SimpleChannelInboundHandler` takes care of releasing the memory reference to the `ByteBuf` that holds the message.<br>
In `EchoServerHandler` you still have to echo the incoming message to the sender, and the `write()` operation, which is asynchronous, may not complete until after `channelRead()` returns (shown in listing 2.1). For this reason `EchoServerHandler` extends `ChannelInboundHandlerAdapter`, which doesn’t release the message at this point.<br>
The message is released in `channelReadComplete()` in the EchoServerHandler when `writeAndFlush()` is called (listing 2.1).<br>

### Bootstrapping the client

![](https://github.com/mindawei/netty-in-action/wiki/images/00010/05.png)

Note that you could use different transports in the client and server; for example, NIO transport on the server side and OIO transport on the client side. 

Let’s review the important points introduced in this section:
* A `Bootstrap` instance is created to initialize the client.
* An `NioEventLoopGroup` instance is assigned to handle the event processing, which includes creating new connections and processing inbound and outbound data.
* An `InetSocketAddress` is created for the connection to the server.
* An `EchoClientHandler` will be installed in the pipeline when the connection is established.
* After everything is set up, `Bootstrap.connect()` is called to connect to the remote peer.

Having finished the client, you can proceed to build the system and test it out.