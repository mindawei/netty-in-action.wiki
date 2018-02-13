This chapter covers
* Networking in Java
* Introducing Netty
* Netty's core components

Netty is an asynchronous event-driven __network__ application framework for rapid development of maintainable __high performance__ protocol servers & clients

But Netty is ultimately a _framework_, and its architectural approach and design principles are every bit as important as its technical content. Accordingly, we'll be talking about points such as
* Separation of concerns (decoupling business and network logic)
* Modularity and reusability
* Testability as a first-order requirement

## Networking in Java

Network code in Java is like this:
![](https://github.com/mindawei/netty-in-action/wiki/images/00009/NetworkingInJava.png)

And the deal model behind the code is:
![Multiple connections using blocking I/O](https://github.com/mindawei/netty-in-action/wiki/images/00009/01.png "Multiple connections using blocking I/O")

The shortcomings of the model are:
* Waste of resources. At any point many threads could be dormant,waiting for input or output. 
* Hard to support a large number of threads, because each thread requires an allocation of stack memory.
* The overhead of context-switching will be a big trouble.

### Java NIO
The native socket libraries have long included non-blocking calls, which provide considerably more control over the utilization of network resources.
* Using `setsockopt()` you can configure sockets so that read/write calls will return immediately if there is no data.
* You can register a set of non-blocking sockets using the system's event notification API to determine whether any of them have data ready for reading or writing.

Java support for non-blocking I/O was introduced in 2002, with the JDK 1.4 package `java.nio`.

> __New or non-blocking?__
NIO was originally an acronym for New Input/Output, but the Java API has been around long enough that it is no longer new. Most users now think of NIO as signifying non-blocking I/O, whereas blocking I/O is OIO or old input/output. You may also encounter references to plain I/O.

### Selectors
The class `java.nio.channels.Selector` is the linchpin of Java's non-blocking I/O implementation. It uses the __event notification API__ to indicate which, among a set of non-blocking sockets, are ready for I/O. A single thread, as shown in figure, can handle multiple concurrent connections.

![Non-blocking I/O using Selector](https://github.com/mindawei/netty-in-action/wiki/images/00009/02.png "Non-blocking I/O using Selector")

This model provides much better resource management than the blocking I/O model:
* Many connections can be handled with fewer threads, and thus with far less overhead due to memory management and context-switching.
* Threads can be retargeted to other tasks when there is no I/O to handle.

## Introducing Netty
The direct use of low-level APIs exposes complexity and introduces a critical dependency on skills that tend to be in short supply. Hence, a fundamental concept of object orientation: __hide the complexity of underlying implementations behind simpler abstractions__.

<style>
table th:first-of-type {
    width: 15%;
}
</style>

Netty feature summary : 

Category| Netty features|
----|----
Design | Unified API for multiple transport types, both blocking and non-blocking.<br>Simple but powerful threading model.<br>True connectionless datagram socket support.<br>Chaining of logic components to support reuse.<br>
Ease of use | Extensive Javadoc and large example set.<br>No required dependencies beyond JDK 1.6+. (Some optional features may require Java 1.7+ and/or additional dependencies.)
Performance | Better throughput and lower latency than core Java APIs.<br>Reduced resource consumption thanks to pooling and reuse.<br>Minimal memory copying.
Robustness 	| No `OutOfMemoryError` due to slow, fast, or overloaded connection.<br>Eliminates unfair read/write ratio typical of NIO applications in high-speed networks.
Security | Complete SSL/TLS and StartTLS support.<br>Usable in restricted environments such as Applet or OSGI.
Community-driven |  Release early and often.

Advantages of asynchronous and event-driven: 
* Non-blocking network calls free us from having to wait for the completion of an operation. Fully asynchronous I/O builds on this feature and carries it a step further: an asynchronous method returns immediately and notifies the user when it is complete, directly or at a later time.
* Selectors allow us to monitor many connections for events with many fewer threads.

## Netty's core components
In this section we'll discuss Netty's primary building blocks: 
* Channels
* Callbacks
* Futures
* Events and handlers

These building blocks represent different types of constructs: resources, logic, and notifications. Your applications will use them to access the network and the data that flows through it.

### Channels
A Channel is a basic construct of Java NIO. It represents
> an open connection to an entity such as a hardware device, a file, a network socket, or a program component that is capable of performing one or more distinct I/O operations, for example reading or writing.

It can be open or closed, connected or disconnected.

### Callbacks
A callback is simply a method, a reference to which has been provided to another method. This enables the latter to call the former at an appropriate time.

Netty uses callbacks internally when handling events; when a callback is triggered the event can be handled by an implementation of `interface ChannelHandler`. The next listing shows an example: when a new connection has been established the `ChannelHandler` callback `channelActive()`will be called and will print a message.

![](https://github.com/mindawei/netty-in-action/wiki/images/00009/03.png)

### Futures
A `Future` provides another way to notify an application when an operation has completed. 

The JDK ships with `interface java.util.concurrent.Future`, but the provided implementations allow you only to check manually whether the operation has completed or to block until it does. This is quite cumbersome, so Netty provides its own implementation, `ChannelFuture`, for use when an asynchronous operation is executed.

`ChannelFuture` provides additional methods that allow us to register one or more `ChannelFutureListener` instances. The listener’s callback method, `operationComplete()`, is called when the operation has completed. 

Each of Netty’s outbound I/O operations returns a `ChannelFuture`; that is, none of them block. 

Listing 1.3 shows that a ChannelFuture is returned as part of an I/O operation.Here, connect() will return directly without blocking and the call will complete in the background. 

![](https://github.com/mindawei/netty-in-action/wiki/images/00009/04.png)

Listing 1.4 shows how to utilize the ChannelFutureListener. 

![](https://github.com/mindawei/netty-in-action/wiki/images/00009/05.jpg)

A `ChannelFutureListener` is a more elaborate version of a callback. In fact, callbacks and Futures are complementary mechanisms; in combination they make up one of the key building blocks of Netty itself.

### Events and handlers
Netty uses distinct events to notify us about changes of state or the status of operations. Actions might include
* Logging
* Data transformation
* Flow-control
* Application logic

Netty is a networking framework, so events are categorized by their relevance to inbound or outbound data flow. Events that may be triggered by inbound data or an associated change of state include
* Active or inactive connections
* Data reads
* User events
* Error events

An outbound event is the result of an operation that will trigger an action in the future, which may be
* Opening or closing a connection to a remote peer
* Writing or flushing data to a socket

![Inbound and outbound events flowing through a chain of ChannelHandlers](https://github.com/mindawei/netty-in-action/wiki/images/00009/06.png "Inbound and outbound events flowing through a chain of ChannelHandlers")

For now you can think of each handler instance as a kind of callback to be executed in response to a specific event.

### Putting it all together
#### FUTURES, CALLBACKS, AND HANDLERS
Netty’s asynchronous programming model is built on the concepts of `Futures` and callbacks, with the dispatching of events to handler methods happening at a deeper level.  Taken together, these elements provide a processing environment that allows the logic of your application to evolve independently of any concerns with network operations. __This is a key goal of Netty’s design approach.__

Intercepting operations and transforming inbound or outbound data on the fly requires only that you provide callbacks or utilize the Futures that are returned by operations. __This makes chaining operations easy and efficient and promotes the writing of reusable, generic code.__

#### SELECTORS, EVENTS, AND EVENT LOOPS
Under the covers, an EventLoop is assigned to each Channel to handle all of the events, including
* Registration of interesting events
* Dispatching events to ChannelHandlers
* Scheduling further actions

__The EventLoop itself is driven by only one thread that handles all of the I/O events for one Channel and does not change during the lifetime of the EventLoop.__  This simple and powerful design eliminates any concern you might have about synchronization in your ChannelHandlers. 

