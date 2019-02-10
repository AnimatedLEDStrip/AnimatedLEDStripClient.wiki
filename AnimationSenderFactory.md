The `AnimationSenderFactory` object is used to create `AnimationSender` instances. `AnimationSender`s connect to a specified IP and port and can send `AnimationData` instances (as Maps) to the AnimatedLEDStripServer.

## Creating an `AnimationSender`
An `AnimationSender` is created by calling `AnimationSenderFactory.create()`. `create` takes three optional arguments:
- ipAddress: The IP that the client should connect to (defaults to 10.0.0.254)
- port: The port that the client should connect to (defaults to 5)
- connectAttemptLimit: Specify how many times the client should try to connect/reconnect to the server before giving up.

### Default `AnimationSender`
The `AnimationSenderFactory` object can store a reference to an `AnimationSender` to use as the default sender if no other sender is specified. This is used by the `AnimationData.send()` extension function ([see below](https://github.com/AnimatedLEDStrip/AnimatedLEDStripClient/wiki/_new#sending-data)). To specify an `AnimationSender` as the default sender, call `setAsDefaultSender()` on that instance.

## Starting an `AnimationSender`
Once your `AnimationSender` has been created, now you have to call that instance's `start()` method to start the connection. This will create a new coroutine that will connect to the server.

## Sending data
There are two ways to send animation data using an `AnimationSender`. The easiest way is to call the `AnimationData.send()` extension function also defined in this library. `send()` takes one optional argument: an `AnimationSender` which will be used to send the data. If no `AnimationSender` is specified, `send()` will use the [default sender](https://github.com/AnimatedLEDStrip/AnimatedLEDStripClient/wiki/_new#default-animationsender) as specified by the `AnimationSenderFactory`.

When called on an `AnimationData` instance, `send()` will create a Map with the data, then will send it to the specified `AnimationSender`'s `send()` method, which will send the Map to the server, where it will be converted back into an `AnimationData` instance.

The other way to send data would be to call the `AnimationSender`'s `send()` method directly, with a Map to be sent to the server.

## Callbacks
The `AnimationSender` class allows for custom lambdas to be run at specified times during the `AnimationSender`'s lifetime.

### OnReceive
The onReceive callback is likely the most useful as it is called whenever the `AnimationSender` receives a Map from the server. It passes the Map<*, *> on to the lambda so it can be used. This can be set by calling `setOnReceiveCallback { }` on the `AnimationSender` instance.

### OnConnect
The onConnect callback is called when the `AnimationSender` successfully connects to the server. This can be set with `setOnConnectCallback { }`.

### OnDisconnect
The onDisconnect callback is called when the `AnimationSender` loses connection to the server. This can be set with `setOnDisconnectCallback { }`.

## Stopping an `AnimationSender`
To stop an `AnimationSender` and disconnect it from the server, call the `end()` method on the `AnimationSender` instance.