This chapter covers
* Technical and architectural aspects of Netty
* `Channel`, `EventLoop`, and `ChannelFuture`
* `ChannelHandler` and `ChannelPipeline`
* Bootstrapping

<!-- more -->

## Channel, EventLoop, and ChannelFuture
These can be thought of as representing Netty’s networking abstraction:
* `Channel` — `Sockets`
* `EventLoop` — Control flow, multithreading, concurrency
* `ChannelFuture` — Asynchronous notification

### Interface Channel
Basic I/O operations (`bind()`, `connect()`, `read()`, and `write()`) depend on `class Socket`. Netty’s `Channel` interface provides an API that greatly reduces the complexity of working directly with `Sockets`. Additionally, `Channel` is the root of an extensive class hierarchy having many predefined, specialized implementations, of which the following is a short list:
* EmbeddedChannel
* LocalServerChannel
* NioDatagramChannel
* NioSctpChannel
* NioSocketChannel

### Interface EventLoop
The `EventLoop` defines Netty’s core abstraction for handling events that occur during the lifetime of a connection. For now, figure 3.1 illustrates at a high level the relationships among `Channels`, `EventLoops`, `Threads`, and `EventLoopGroups`. These relationships are:
* An `EventLoopGroup` contains one or more `EventLoops`.
* An `EventLoop` is bound to a single `Thread` for its lifetime.
* All I/O events processed by an `EventLoop` are handled on its dedicated `Thread`.
* A `Channel` is registered for its lifetime with a single `EventLoop`.
* A single `EventLoop` may be assigned to one or more `Channels`.
 
![Figure 3.1 Channels, EventLoops, and EventLoopGroups](https://github.com/mindawei/netty-in-action/wiki/images/00011/01.png "Figure 3.1 Channels, EventLoops, and EventLoopGroups")

Note that this design, in which the I/O for a given `Channel` is executed by the same `Thread`, virtually eliminates the need for synchronization.

### Interface ChannelFuture
Netty provides `ChannelFuture`, whose `addListener()` method registers a `ChannelFutureListener` to be notified when an operation has completed (whether or not successfully).

>__MORE ON CHANNELFUTURE__ 
Think of a `ChannelFuture` as a placeholder for the result of an operation that’s to be executed in the future. It is certain that it will be executed and all operations belonging to the same `Channel` are guaranteed to be executed in the order in which they were invoked.

## ChannelHandler and ChannelPipeline
### Interface ChannelHandler
From the application developer’s standpoint, the primary component of Netty is the `ChannelHandler`, which serves as the container for all application logic that applies to handling inbound and outbound data. 

In fact, a `ChannelHandler` can be dedicated to almost any kind of action, such as converting data from one format to another or handling exceptions thrown during processing.

### Interface ChannelPipeline
A `ChannelPipeline` provides a container for a chain of `ChannelHandlers` and defines an API for propagating the flow of inbound and outbound events along the chain. When a `Channel` is created, it is automatically assigned its own `ChannelPipeline`.

`ChannelHandlers` are installed in the `ChannelPipeline` as follows:
* A `ChannelInitializer` implementation is registered with a `ServerBootstrap`.
* When `ChannelInitializer.initChannel()` is called, the `ChannelInitializer` installs a custom set of `ChannelHandler`s in the pipeline.
* The `ChannelInitializer` removes itself from the ChannelPipeline.

Figure 3.2 shows the derivation of `ChannelInboundHandler` and `ChannelOutboundHandler` from `ChannelHandler`.

![Figure 3.2 ChannelHandler class hierarchy](https://github.com/mindawei/netty-in-action/wiki/images/00011/02.png "Figure 3.2 ChannelHandler class hierarchy")

Figure 3.3 illustrates the distinction between inbound and outbound data flow in a Netty application.

![Figure 3.3 ChannelPipeline with inbound and outbound ChannelHandlers](https://github.com/mindawei/netty-in-action/wiki/images/00011/03.png "Figure 3.3 ChannelPipeline with inbound and outbound ChannelHandlers")

>__More on inbound and outbound handlers__
An event can be forwarded to the next handler in the current chain by using the `ChannelHandlerContext` that’s supplied as an argument to each method. Because you’ll sometimes ignore uninteresting events, Netty provides the abstract base classes `ChannelInboundHandlerAdapter` and `ChannelOutboundHandlerAdapter`. Each provides method implementations that simply pass the event to the next handler by calling the corresponding method on the `ChannelHandlerContext`. You can then extend the class by overriding the methods that interest you.

What will happen when the two categories of handlers are mixed in the same `ChannelPipeline`? Although both inbound and outbound handlers extend `ChannelHandler`, Netty distinguishes implementations of `ChannelInboundHandler` and `ChannelOutboundHandler` and __ensures that data is passed only between handlers of the same directional type__.

When a `ChannelHandler` is added to a `ChannelPipeline`, it’s assigned a `ChannelHandlerContext`, which represents the binding between a `ChannelHandler` and the `ChannelPipeline`.

There are two ways of sending messages in Netty:
* Write directly to the `Channel`, cause the message to start from the tail of the `ChannelPipeline`.
* Write to a `ChannelHandlerContext` object associated with a `ChannelHandler`, cause the message to start from the _next_ handler in the `ChannelPipeline`.

### A closer look at ChannelHandlers
There are a few adapter classes that reduce the effort of writing custom `ChannelHandlers` to a bare minimum, because they provide default implementations of all the methods defined in the corresponding interface.

These are the adapters you’ll call most often when creating your custom handlers:
* `ChannelHandlerAdapter`
* `ChannelInboundHandlerAdapter`
* `ChannelOutboundHandlerAdapter`
* `ChannelDuplexHandlerAdapter`

### Encoders and decoders
When you send or receive a message with Netty, a data conversion takes place. An inbound message will be _decoded_ ; that is, converted from bytes to another format, typically a Java object. If the message is outbound, the reverse will happen: it will be _encoded_ to bytes from its current format. The reason for both conversions is simple: network data is always a series of bytes.

All of the encoder/decoder adapter classes provided by Netty implement either `ChannelInboundHandler` or `ChannelOutboundHandler`.

You’ll find that for inbound data the `channelRead` method/event is overridden. This method is called for each message that’s read from the inbound `Channel`. It will then call the `decode()` method of the provided decoder and forward the decoded bytes to the next `ChannelInboundHandler` in the pipeline. 

The pattern for outbound messages is the reverse: an encoder converts the message to bytes and forwards them to the next `ChannelOutboundHandler`.

### Abstract class SimpleChannelInboundHandler
Most frequently your application will employ a handler that receives a decoded message and applies business logic to the data. To create such a `ChannelHandler`, you need only extend the base class `SimpleChannelInboundHandler<T>`, where `T` is the Java type of the message you want to process. 

The most important method in a handler of this type is `channelRead0(ChannelHandlerContext,T)`. 

## Bootstrapping
Netty’s bootstrap classes provide containers for the configuration of an application’s network layer.

>__CONNECTION-ORIENTED PROTOCOLS__
Please keep in mind that strictly speaking the term “connection” applies only to connection-oriented protocols such as TCP, which guarantee ordered delivery of messages between the connected endpoints.

Accordingly, there are two types of bootstraps: one intended for clients (called simply `Bootstrap`), and the other for servers (`ServerBootstrap`).

Next table compares the two types of bootstraps.

Category| Bootstrap| ServerBootstrap |
----|---- |----
Networking function | Connects to a remote host and port | Binds to a local port
Number of EventLoopGroups | 1 | 2

Bootstrapping a client requires only a single `EventLoopGroup`, but a `ServerBootstrap` requires two (which can be the same instance). Why?

A server needs two distinct sets of `Channels`. The first set will contain a single `ServerChannel` representing the server’s own listening socket, bound to a local port. The second set will contain all of the `Channels` that have been created to handle incoming client connections — one for each connection the server has accepted. Figure 3.4 illustrates this model, and shows why two distinct `EventLoopGroups` are required.

![Figure 3.4 Server with two EventLoopGroups](https://github.com/mindawei/netty-in-action/wiki/images/00011/04.png "Figure 3.4 Server with two EventLoopGroups")

The `EventLoopGroup` associated with the `ServerChannel` assigns an `EventLoop` that is responsible for creating `Channels` for incoming connection requests. Once a connection has been accepted, the second `EventLoopGroup` assigns an `EventLoop` to its `Channel`.