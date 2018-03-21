Disclaimer: this is a work in progress.

What is described here are high level APIs.  These are intended for end users.  They may not expose all possible functionality of the underlying C++ libraries.  There will probably be a low level/internal API which exposes all (or nearly all) functionality, but which isn't intended for end users.  As with the [client internal API](https://mdavidsaver.github.io/p4p/internal.html) the intent in documenting it at all is to enable a suitable motivated individual to extend or create new high level APIs.

## Use cases

These APIs are based around two use case.  The first is the Process Variable (PV) concept as it was always existed in the EPICS world.  A common data value observed via subscription by multiple clients.  All clients see the same value, and treated as indistinguishable from each other for the purposes of the Get and Monitor operations.  For the purposes of the following discussion, this will be referred to as a Shared State PV.

[I'm trying not to having 'class PV' which so many other libraries also have]

This case allows for some restrictions.

* The visible Type of a Shared State PV may not depend on the client pvRequest.
* The Get operation may not have side-effects.  (eg. must only access cached Value)
* Each update is sent to all subscribers.  (subscriber list is not exposed)

A variation on this avoids the need to cache a "current" value, but does not support the Get operation.

The second case is related to the RPC operation.  The RPC operation accepts a single request Value and delivers a single result Value.  This is sequential such that the request value is received entirely before the RPC server handling code may examine it.  This code must then provide the entire result Value before the underlying server code will begin to send it.

The Monitor operation has two concepts which can be combined to yield an RPC-like operation with a multi-part result.  These are the notion of a a subscription having a last and final update, and having per-subscription flow control.
For the purposes of this discussion, this concept is called a Streaming PV.

This case allows for some restrictions.

* get/put operations not supported

## Modules

The following describes the "raw" interface which is entirely callback based.
In addition, convienence wrappers will be provided to handle put/rpc work in
either an OS worker thread pool, DLS cothread or asyncio coroutine.

### p4p.server.raw

The entry point from the core server code is the Provider interface to be implemented
by user code.

```py
class Provider(object):
    def testPV(self, name):
        """Return bool to indicate if this server provides the named PV.
        """
        raise NotImplementedError()
    def makePV(self, name, peer=None):
        """Called each time a client creates a new channel.
           Must return an sub-class of SharedPV or StreamPV.

           (peer is a placeholder which will eventually provide access to peer host:port and auth. info)
        """
        raise NotImplementedError()
```

The SharedPV class holds a list of subscribers, and optionally a cache of the last Value post()'d
to it.


```py
class SharedPV(object):
    def __init__(self, current=None, type=None, deffifo=4, maxfifo=4):
        """
           Either 'current' or 'type' must be provided.  current=None prevents the Get operation,
           but avoids storing/copying Values passed to post()

           The size of the subscriber FIFOs is determined by deffifo, maxfifo, and
           the client requested FIFO size (if provided).  (4 is a placeholder)
        """

    # cached value of this PV accessed by Get operation
    current = current

    def post(self, value=None):
        """User code calls this to send a subscription update to all clients.
           The changed mask of 'value' determines which parts/fields are sent.

           This method attempts to add an update to the FIFO of each subscribing client.
           If a client FIFO is full, the new update is "squashed" with the last entry in
           the FIFO and the overflow mask is updated (not exposed).
        """

    def put(self, op, value):
        """User code implements this method to handle each client Put.
           This base class method must be called if constructed with current=None.

           The changed mask of 'value' reflects fields which the remote client
           has provided.  The state of the other fields depends on self.current
           If self.current is None, then all unchanged fields of 'value' have an arbitrary default value.
           If self.current is not None, then unchanged fields of 'value' are copies.

           The Operation 'op' must be used to signal completion to the remote client.
           This method may be called again before completion is signaled.  User code
           must handle this case.
        """

    def rpc(self, op, value):
        """User code implements this method to handle each RPC request.

           Technically similar to put().  All fields are 'changed' (changed mask can be ignored).
        """

class Operation(object):
    peer=None # cf. Provider.makePV
    channel = SharedPV()
    request = Value() # client provided pvRequest
    cancelled = False # set if remote client cancels us

    def done(self, val=None):
        """Indicate successful completion to client.
        """
    def error(self, msg):
        """Indicate Unsuccessfull completion to client.
        """

    def info(self, msg):
        pass
    def warn(self, msg):
        """Send log message to remote client.  Does not indicate completion.
           May be called multiple times before done()/error().
        """


class StreamPV(object):
    def rpc(self, op, value):
        pass # same as SharedPV.rpc

    def stream(self, strm):
        """A new stream is requested (opened?).
        """

def Stream(object):
    peer=None # cf. Provider.makePV
    channel = object() # tbd. object shared between all rpc()/stream() on one Channel
    request = Value() # client provided pvRequest

    def __init__(self, deffifo=4, maxfifo=4):
        """
           The size of the subscriber FIFOs is determined by deffifo, maxfifo, and
           the client requested FIFO size (if provided).  (4 is a placeholder)
        """

    def post(self, val=None):
        """Send another Value.
        """
    def done(self):
        """Indicate completion to client.
        """

    def info(self, msg):
        pass
    def warn(self, msg):
        """Send log message to remote client.  Does not indicate completion.
           May be called multiple times before done()/error().
        """

```

The Operation and Stream objects will complate w/ error and log a warning if they are GC'd before Operation.done() or Stream.done() is called.
