An `AnimationSender` connects to a specified IP and port and can send `AnimationData` instances to the `AnimatedLEDStripServer` at that IP.

## Starting an `AnimationSender`
Once your `AnimationSender` has been created by the [`AnimationSenderFactory`](AnimationSenderFactory), now you have to call that instance's `start()` method to start the connection. This will create a new coroutine that will connect to the server.

## Stopping an `AnimationSender`
To stop a sender and disconnect it from the server, call the `end()` method on the `AnimationSender` instance.

## `setIPAddress()`
The `setIPAddress` method will first disconnect the sender from the server it is connected to, change the IP address, and then attempt to connect to the server at the new IP.

## Sending data
There are two ways to send animation data using an `AnimationSender`. The easiest way is to call the `AnimationData.send()` extension function also defined in this library. `send()` takes one optional argument: an `AnimationSender` which will be used to send the data. If no `AnimationSender` is specified, `send()` will use the [default sender](AnimationSenderFactory#default-animationsender) as specified by the `AnimationSenderFactory`.

The other way to send data would be to call the `AnimationSender`'s `send()` method directly, with an `AnimationData` instance to be sent to the server.

## Callbacks
The `AnimationSender` class allows for custom lambdas to be run at specified times during the `AnimationSender`'s lifetime.

### OnReceive
The `onReceive` callback is called whenever the sender receives an `AnimationData` instance from the server. The `AnimationData` instance is passed to your callback. Use the `onNewAnimation` and `onEndAnimation` callbacks if you want to separate out `ENDANIMATION`s from regular animations. Runs before the `onNewAnimation` and `onEndAnimation` callbacks.

### OnNewAnimation
The `onNewAnimation` callback is called whenever the sender receives an `AnimationData` instance from the server whose animation is not `ENDANIMATION`. The `AnimationData` instance is passed to your callback. Runs after the `onReceive` callback.

### OnEndAnimation
The `onEndAnimation` callback is called whenever the sender receives an `AnimationData` instance from the server whose animation is `ENDANIMATION`. The `AnimationData` instance is passed to your callback. Runs after the `onReceive` callback.

### OnConnect
The `onConnect` callback is called when the sender successfully connects to the server. The IP that you just connected to is passed to your callback as a String.

### OnDisconnect
The `onDisconnect` callback is called when the sender loses connection to the server. The IP that just disconnected is passed to your callback as a String.