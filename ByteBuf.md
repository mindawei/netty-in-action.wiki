This chapter covers
* `ByteBuf` — Netty’s data container
* API details
* Use cases
* Memory allocation

<!-- more -->

## The ByteBuf API

Netty’s API for data handling is exposed through two components — abstract class `ByteBuf` and interface `ByteBufHolder`.

These are some of the advantages of the `ByteBuf` API:
* It’s extensible to user-defined buffer types.
* Transparent zero-copy is achieved by a built-in composite buffer type.
* Capacity is expanded on demand (as with the JDK `StringBuilder`).
* Switching between reader and writer modes doesn’t require calling `ByteBuffer’s flip()` method.
* Reading and writing employ distinct indices.
* Method chaining is supported.
* Reference counting is supported.
* Pooling is supported.

## Class ByteBuf — Netty’s data container
### How it works
* `ByteBuf` maintains two distinct indices: one for reading and one for writing.
* `ByteBuf` methods whose names begin with `read` or `write` advance the corresponding index, whereas operations that begin with `set` and `get` _do not_.
*  The maximum capacity of a `ByteBuf` can be specified, and attempting to move the write index past this value will trigger an exception. (The default limit is `Integer.MAX_VALUE`.)

Figure 5.1 shows the layout and state of an empty `ByteBuf`.

![Figure 5.1 A 16-byte ByteBuf with its indices set to 0](https://github.com/mindawei/netty-in-action/wiki/images/00013/01.png "Figure 5.1 A 16-byte ByteBuf with its indices set to 0")

### ByteBuf usage patterns
#### HEAP BUFFERS
The most frequently used `ByteBuf` pattern stores the data in the heap space of the JVM. Referred to as a _backing array_, this pattern provides fast allocation and deallocation in situations where pooling isn’t in use. 
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/02.png)

__NOTE__ Attempting to access a backing array when `hasArray()` returns `false` will trigger an `UnsupportedOperationException`. This pattern is similar to uses of the JDK’s `ByteBuffer`.

#### DIRECT BUFFERS
_Direct buffer_ is another `ByteBuf` pattern. The `ByteBuffer` class that was introduced in JDK 1.4 with NIO allows a JVM implementation to allocate memory via native calls. This aims to avoid copying the buffer’s contents to (or from) an intermediate buffer before (or after) each invocation of a native I/O operation. 

The Javadoc for `ByteBuffer` states explicitly, “The contents of direct buffers will reside outside of the normal garbage-collected heap.” This explains why direct buffers are ideal for network data transfer. If your data were contained in a heap-allocated buffer, the JVM would, in fact, copy your buffer to a direct buffer internally before sending it through the socket.

The primary disadvantage of direct buffers is that they’re somewhat more expensive to allocate and release than are heap-based buffers. 
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/03.png)

#### COMPOSITE BUFFERS
_Composite buffer_ presents an aggregated view of multiple `ByteBufs`. Here you can add and delete `ByteBuf` instances as needed, a feature entirely absent from the JDK’s `ByteBuffer` implementation.

__WARNING__ The `ByteBuf` instances in a `CompositeByteBuf` may include both direct and nondirect allocations. If there is only one instance, calling `hasArray()` on a `CompositeByteBuf` will return the `hasArray()` value of that component; otherwise it will return `false`.

`CompositeByteBuf` eliminates unnecessary copying while exposing the common `ByteBuf` API. Figure 5.2 shows the resulting message layout.

![Figure 5.2 CompositeByteBuf holding a header and body](https://github.com/mindawei/netty-in-action/wiki/images/00013/04.png "Figure 5.2 CompositeByteBuf holding a header and body")

The following listing shows how this requirement would be implemented using the JDK’s `ByteBuffer`.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/05.png)

The next listing shows a version using `CompositeByteBuf`.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/06.png)

`CompositeByteBuf` may not allow access to a backing array, so accessing the data in a `CompositeByteBuf` resembles the direct buffer pattern, as shown next.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/07.png)

Note that Netty optimizes socket I/O operations that employ `CompositeByteBuf`, eliminating whenever possible the performance and memory usage penalties that are incurred with the JDK’s buffer implementation.

## Byte-level operations
### Random access indexing
The next listing shows that the encapsulation of storage mechanisms makes it very simple to iterate over the contents of a `ByteBuf`.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/08.png)

Note that accessing the data using one of the methods that takes an index argument doesn’t alter the value of either `readerIndex` or `writerIndex`. Either can be moved manually if necessary by calling `readerIndex(index)` or `writerIndex(index)`.

### Sequential access indexing
While `ByteBuf` has both reader and writer indices, the JDK’s `ByteBuffer` has only one, which is why you have to call `flip()` to switch between read and write modes. Figure 5.3 shows how a `ByteBuf` is partitioned by its two indices into three areas.
![Figure 5.3 ByteBuf internal segmentation](https://github.com/mindawei/netty-in-action/wiki/images/00013/09.png "Figure 5.3 ByteBuf internal segmentation")

### Discardable bytes
Figure 5.4 shows the result of calling `discardReadBytes()` on the buffer shown in figure 5.3. You can see that the space in the discardable bytes segment has become available for writing. Note that there’s no guarantee about the contents of the writable segment after `discardReadBytes()` has been called.
![Figure 5.4 ByteBuf after discarding read bytes](https://github.com/mindawei/netty-in-action/wiki/images/00013/10.png "Figure 5.4 ByteBuf after discarding read bytes")

While you may be tempted to call `discardReadBytes()` frequently to maximize the writable segment, please be aware that this will most likely cause memory copying because the readable bytes (marked CONTENT in the figures) have to be moved to the start of the buffer.

### Readable bytes
This listing shows how to read all readable bytes.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/11.png)

### Writable bytes
The following listing is an example that fills the buffer with random integer values until it runs out of space.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/12.png)

### Index management
You can set and reposition the `ByteBuf` readerIndex and writerIndex by calling `markReaderIndex()`, `markWriterIndex()`, `resetReaderIndex()`, and `resetWriterIndex()`. 

You can also move the indices to specified positions by calling `readerIndex(int)` or `writerIndex(int)`.

Figure 5.6 shows the `ByteBuf` after `clear()` is called (Before is Figure 5.3).
![Figure 5.6 After clear() is called](https://github.com/mindawei/netty-in-action/wiki/images/00013/13.png "Figure 5.6 After clear() is called")

### Search operations
There are several ways to determine the index of a specified value in a `ByteBuf`. The simplest of these uses the `indexOf()` methods. 

This listing shows an example of searching for a carriage return character (\r).
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/14.png)

### Derived buffers
A _derived buffer_ provides a view of a `ByteBuf` that represents its contents in a specialized way. Such views are created by the following methods:
* `duplicate()`
* `slice()`
* `slice(int, int)`
* `Unpooled.unmodifiableBuffer(…)`
* `order(ByteOrder)`
* `readSlice(int)`

Each returns a new `ByteBuf` instance with its own reader, writer, and marker indices. The internal storage is shared just as in a JDK `ByteBuffer`. This makes a derived buffer inexpensive to create, but it also means that __if you modify its contents you are modifying the source instance as well__, so beware.

> __BYTEBUF COPYING__ If you need a true copy of an existing buffer, use `copy()` or `copy(int,int)`. Unlike a derived buffer, the `ByteBuf` returned by this call has an independent copy of the data.

The next listing shows how to work with a `ByteBuf` segment using `slice (int, int)`.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/15.png)

Now let’s see how a copy of a `ByteBuf` segment differs from a slice.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/16.png)

### Read/write operations
The following table lists the most frequently used `get()` methods. 
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/17.png)

The following table lists the most frequently used `set()` methods.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/18.png)

The following listing illustrates the use of `get()` and `set()` methods, showing that they don’t alter the read and write indices.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/19.png)

The following table lists the most frequently used `read()` methods.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/20.png)

The following table lists the most frequently used `write()` methods.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/21.png)

Listing 5.13 shows these methods in use.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/22.png)

### More operations
Table 5.5 lists additional useful operations provided by `ByteBuf`.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/23.png)

## Interface ByteBufHolder
`ByteBufHolder` has just a handful of methods for access to the underlying data and reference counting. Table 5.6 lists them (leaving aside those it inherits from `ReferenceCounted`).
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/24.png)

`ByteBufHolder` is a good choice if you want to implement a message object that stores its payload in a `ByteBuf`.

## ByteBuf allocation
### On-demand: interface ByteBufAllocator
To reduce the overhead of allocating and deallocating memory, Netty implements pooling with the `interface ByteBufAllocator`.

Table 5.7 lists the operations provided by `ByteBufAllocator`.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/25.png)

You can obtain a reference to a `ByteBufAllocator` either from a `Channel` (each of which can have a distinct instance) or through the `ChannelHandlerContext` that is bound to a `ChannelHandler`. 
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/26.png)

Netty provides two implementations of ByteBufAllocator: `PooledByteBufAllocator` and `UnpooledByteBufAllocator`. The former pools `ByteBuf` instances to improve performance and minimize memory fragmentation. This implementation uses an efficient approach to memory allocation known as __jemalloc__ that has been adopted by a number of modern OSes. 

### Unpooled buffers
Netty provides a utility class called `Unpooled`, which provides static helper methods to create unpooled `ByteBuf` instances. The following table lists the most important of these methods.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/27.png)

### Class ByteBufUtil
`ByteBufUtil` provides static helper methods for manipulating a `ByteBuf`.
* `hexdump()`
* `boolean equals(ByteBuf, ByteBuf)`

## Reference counting
_Reference counting_ is a technique for optimizing memory use and performance by releasing the resources held by an object when it is no longer referenced by other objects. Netty introduced reference counting in version 4 for `ByteBuf` and `ByteBufHolder`, both of which implement `interface ReferenceCounted`. 

_Reference counting_ is essential to pooling implementations, such as `PooledByteBufAllocator`, which reduces the overhead of memory allocation. Examples are shown in the next two listings.
![](https://github.com/mindawei/netty-in-action/wiki/images/00013/28.png)

Trying to access a reference-counted object that’s been released will result in an `IllegalReferenceCountException`.

>__WHO IS RESPONSIBLE FOR RELEASE?__
In general, the last party to access an object is responsible for releasing it.

 
