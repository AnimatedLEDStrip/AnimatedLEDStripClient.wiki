## Creating an `AnimationSender`
The `AnimationSenderFactory` object is used to create `AnimationSender` instances.
An `AnimationSender` is created by calling `AnimationSenderFactory.create()`. `create` takes three optional arguments:
- `ipAddress`: The IP address of the server (defaults to `10.0.0.254`)
- `port`: The port that the client should connect to (defaults to `5`)
- `connectAttemptLimit`: Specify how many times the client should try to connect/reconnect to the server before giving up (defaults to `5`)

### Default `AnimationSender`
The `AnimationSenderFactory` object can store a reference to an `AnimationSender` to use as the default sender if no other sender is specified. This is used by the [`AnimationData.send()`](#sending-data) extension function. To specify an `AnimationSender` as the default sender, call `setAsDefaultSender()` on that instance.

## Starting an `AnimationSender`
Once your `AnimationSender` has been created by the `AnimationSenderFactory`, now you have to call that instance's `start()` method to start the connection. A new coroutine will be created to connect to the server and then listen for messages.

## Stopping an `AnimationSender`
To stop a sender and disconnect it from the server, call the `end()` method on the `AnimationSender` instance.

## `setIPAddress()`
The `setIPAddress` method will first disconnect the sender from the server it is connected to, change the IP address, and then attempt to connect to the server at the new IP.

## Sending Data
There are two ways to send animation data using an `AnimationSender`. The easiest way is to call the `AnimationData.send()` extension function also defined in this library. `send()` takes one optional argument: an `AnimationSender` which will be used to send the data. If no `AnimationSender` is specified, `send()` will use the [default sender](#default-animationsender) as specified by the `AnimationSenderFactory`.

The other way to send data would be to call the `AnimationSender`'s `send()` method directly, with an `AnimationData` instance to be sent to the server.

## Receiving Data
The Kotlin library uses callbacks to allow you to specify what to do with data that is received.

### Callbacks
The `AnimationSender` class allows for custom lambdas to be run at specified times during the `AnimationSender`'s lifetime.

#### OnReceive
The `onReceive` callback is called whenever the sender receives an `AnimationData` instance from the server. The `AnimationData` instance is passed to your callback. Use the `onNewAnimation` and `onEndAnimation` callbacks if you want to separate out `ENDANIMATION`s from regular animations. Runs before the `onNewAnimation` and `onEndAnimation` callbacks.

#### OnNewAnimation
The `onNewAnimation` callback is called whenever the sender receives an `AnimationData` instance from the server whose animation is not `ENDANIMATION`. The `AnimationData` instance is passed to your callback. Runs after the `onReceive` callback.

#### OnEndAnimation
The `onEndAnimation` callback is called whenever the sender receives an `AnimationData` instance from the server whose animation is `ENDANIMATION`. The `AnimationData` instance is passed to your callback. Runs after the `onReceive` callback.

## Other Callbacks
The Kotlin library also includes callbacks for events such as connections or disconnections from the server.

### OnConnect
The `onConnect` callback is called when the sender successfully connects to the server. The IP that you just connected to is passed to your callback as a String.

### OnDisconnect
The `onDisconnect` callback is called when the sender loses connection to the server. The IP that just disconnected is passed to your callback as a String.