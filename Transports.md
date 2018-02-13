This chapter covers
* OIO—blocking transport
* NIO—asynchronous transport
* Local transport—asynchronous communications within a JVM
* Embedded transport—testing your `ChannelHandlers`

<!-- more -->

## Case study: transport migration
### Using OIO and NIO without Netty
We’ll present blocking (OIO) and asynchronous (NIO) versions of the application that use only the JDK APIs. The next listing shows the blocking implementation. 

![](https://github.com/mindawei/netty-in-action/wiki/images/00012/01.png)

The non-blocking version is shown in the following listing.

![](https://github.com/mindawei/netty-in-action/wiki/images/00012/02.png)

### Using OIO and NIO with Netty

![](https://github.com/mindawei/netty-in-action/wiki/images/00012/03.png)

### Non-blocking Netty version

![](https://github.com/mindawei/netty-in-action/wiki/images/00012/04.png)

Because Netty exposes the same API for every transport implementation, whichever you choose, your code remains virtually unaffected. 

## Transport API
At the heart of the transport API is `interface Channel`, which is used for all I/O operations. The `Channel` class hierarchy is shown in figure 4.1.

A `Channel` has a `ChannelPipeline` and a `ChannelConfig` assigned to it. The `ChannelConfig` holds all of the configuration settings for the `Channel` and supports hot changes. 

Since `Channels` are unique, declaring `Channel` as a subinterface of `java.lang.Comparable` is intended to guarantee ordering. Thus, the implementation of `compareTo()` in `AbstractChannel` throws an `Error` if two distinct `Channel` instances return the same hash code.

![Figure 4.1 Channel interface hierarchy](https://github.com/mindawei/netty-in-action/wiki/images/00012/05.png "Figure 4.1 Channel interface hierarchy")

Typical uses for ChannelHandlers include:
* Transforming data from one format to another
* Providing notification of exceptions
* Providing notification of a `Channel` becoming active or inactive
* Providing notification when a `Channel` is registered with or deregistered from an `EventLoop`
* Providing notification about user-defined events

>__INTERCEPTING FILTER__ 
The `ChannelPipeline` implements a common design pattern, Intercepting Filter. UNIX pipes are another familiar example: commands are chained together, with the output of one command connecting to the input of the next in line.

You can also modify a `ChannelPipeline` on the fly by adding or removing `ChannelHandler` instances as needed.

In addition to accessing the assigned `ChannelPipeline` and `ChannelConfig`, you can make use of `Channel` methods, the most important of which are listed in the following table.

Method name | Description |
----|----
eventLoop | Returns the `EventLoop` that is assigned to the `Channel`.
pipeline  | Returns the `ChannelPipeline` that is assigned to the `Channel`.
isActive  | Returns true if the `Channel` is active. The meaning of active may depend on the underlying transport. For example, a `Socket` transport is active once connected to the remote peer, whereas a `Datagram` transport would be active once it’s open.
localAddress | Returns the local `SocketAddress`. 
remoteAddress |  Returns the remote `SocketAddress`.
write | Writes data to the remote peer. This data is passed to the `ChannelPipeline` and queued until it’s flushed.
flush | Flushes the previously written data to the underlying transport, such as a `Socket`.
writeAndFlush | A convenience method for calling `write()` followed by `flush()`.

Consider the common task of writing data and flushing it to the remote peer. The following listing illustrates the use of `Channel.writeAndFlush()` for this purpose.

![](https://github.com/mindawei/netty-in-action/wiki/images/00012/06.png)

Netty’s `Channel` implementations are __thread-safe__, so you can store a reference to a `Channel` and use it whenever you need to write something to the remote peer, even when many threads are in use. 

![](https://github.com/mindawei/netty-in-action/wiki/images/00012/07.png)

## Included transports

The following table lists all of the transports provided by Netty.


Name | Package | Description |
----|----|----
NIO |io.netty.channel.socket.nio | Uses the `java.nio.channels` package as a foundation — a selector-based approach.
Epoll | io.netty.channel.epoll | Uses JNI for `epoll()` and non-blocking IO. This transport supports features available only on Linux, such as `SO_REUSEPORT`, and is faster than the NIO transport as well as fully non-blocking.
OIO | io.netty.channel.socket.oio | Uses the `java.net` package as a foundation—uses blocking streams.
Local | io.netty.channel.local | A local transport that can be used to communicate in the VM via pipes.
Embedded | io.netty.channel.embedded | An embedded transport, which allows using `ChannelHandlers` without a true network-based transport. This can be quite useful for testing your `ChannelHandler implementations`.


### NIO — non-blocking I/O
The basic concept behind the selector is to serve as a registry where you request to be notified when the state of a `Channel` changes. The possible state changes are
* A new `Channel` was accepted and is ready.
* A `Channel` connection was completed.
* A `Channel` has data that is ready for reading.
* A `Channel` is available for writing data.

The following table represent the bit patterns defined by class `java.nio.channels.SelectionKey`.

Method name | Description |
----|----
OP_ACCEPT | Requests notification when a new connection is accepted, and a Channel is created.
OP_CONNECT | Requests notification when a connection is established.
OP_READ | Requests notification when data is ready to be read from the Channel.
OP_WRITE | Requests notification when it is possible to write more data to the Channel. This handles cases when the socket buffer is completely filled, which usually happens when data is transmitted more rapidly than the remote peer can handle.

These internal details of NIO are hidden by the user-level API common to all of Netty’s transport implementations. Figure 4.2 shows the process flow.
 
![Figure 4.2 Selecting and processing state changes](https://github.com/mindawei/netty-in-action/wiki/images/00012/08.png "Figure 4.2 Selecting and processing state changes")

>__Zero-copy__
Zero-copy is a feature currently available only with NIO and Epoll transport. It allows you to quickly and efficiently move data from a file system to the network without copying from kernel space to user space, which can significantly improve performance in protocols such as FTP or HTTP. This feature is not supported by all OSes. Specifically it is not usable with file systems that implement data encryption or compression—only the raw content of a file can be transferred. Conversely, transferring files that have already been encrypted isn’t a problem.

### Epoll—native non-blocking transport for Linux
Netty provides an NIO API for Linux that uses epoll in a way that’s more consistent with its own design and less costly in the way it uses interrupts. Consider utilizing this version if your applications are intended for Linux; you’ll find that performance under heavy load is superior to that of the JDK’s NIO implementation.

The semantics of this transport are identical to those shown in figure 4.2, and its use is straightforward. For an example, refer to listing 4.4. To substitute epoll for NIO in that listing, replace `NioEventLoopGroup` with `EpollEventLoopGroup` and `NioServerSocketChannel.class` with `EpollServerSocketChannel.class`.

### OIO — old blocking I/O

![Figure 4.3 OIO processing logic](https://github.com/mindawei/netty-in-action/wiki/images/00012/09.png "Figure 4.3 OIO processing logic")

You may wonder how Netty can support NIO with the same API used for asynchronous transports. The answer is that Netty makes use of the `SO_TIMEOUT Socket` flag, which specifies the maximum number of milliseconds to wait for an I/O operation to complete. If the operation fails to complete within the specified interval, a `SocketTimeoutException` is thrown. Netty catches this exception and continues the processing loop.

### Local transport for communication within a JVM
Netty provides a local transport for asynchronous communication between clients and servers running in the same JVM. 

Because the transport doesn’t accept real network traffic, it can’t interoperate with other transport implementations. Therefore, a client wishing to connect to a server (in the same JVM) that uses this transport must also use it. Apart from this limitation, its use is identical to that of other transports.

### Embedded transport
Netty provides an additional transport that allows you to embed `ChannelHandlers` as helper classes inside other `ChannelHandlers`. In this fashion, you can extend the functionality of a `ChannelHandler` without modifying its internal code.

## Transport use cases
The following table shows the matrix of transports and protocols supported at the time of publication.

Transport |  TCP  |  UDP  |  SCTP |  UDT |  
----|----|----|----|----
NIO | x | x | x | x
Epoll (Linux only) | x | x | - | -
OIO | x | x | x | 

> __Enabling SCTP on Linux__
> SCTP requires kernel support as well as installation of the user libraries. For example, for Ubuntu you would use the following command:
```
# sudo apt-get install libsctp1
```
> For Fedora, you’d use yum:
```
# sudo yum install kernel-modules-extra.x86_64 lksctp-tools.x86_64
```
> Please refer to the documentation of your Linux distribution for more information about how to enable SCTP

Here are the use cases that you’re likely to encounter.
* _Non-blocking code base_ — If you don’t have blocking calls in your code base — or you can limit them — it’s always a good idea to use NIO or epoll when on Linux. While NIO/epoll is intended to handle many concurrent connections, it also works quite well with a smaller number, especially given the way it shares threads among connections.
* _Blocking code base_ — As we’ve already remarked, if your code base relies heavily on blocking I/O and your applications have a corresponding design, you’re likely to encounter problems with blocking operations if you try to convert directly to Netty’s NIO transport. Rather than rewriting your code to accomplish this, consider a phased migration: start with OIO and move to NIO (or epoll if you’re on Linux) once you have revised your code.
* _Communications within the same JVM_ — Communications within the same JVM with no need to expose a service over the network present the perfect use case for local transport. This will eliminate all the overhead of real network operations while still employing your Netty code base. If the need arises to expose the service over the network, you’ll simply replace the transport with NIO or OIO.
* _Testing your ChannelHandler implementations_ — If you want to write unit tests for your `ChannelHandler` implementations, consider using the embedded transport. This will make it easy to test your code without having to create many mock objects. Your classes will still conform to the common API event flow, guaranteeing that the `ChannelHandler` will work correctly with live transports. 

The following table summarizes the use cases we’ve examined.

Application needs | Recommended transport |
----|----
Non-blocking code base or general starting point | NIO (or epoll on Linux)
Blocking code base |  OIO
Communication within the same JVM |  Local
Testing ChannelHandler implementation |  Embedded

