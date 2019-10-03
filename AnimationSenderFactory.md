The `AnimationSenderFactory` object is used to create `AnimationSender` instances. `AnimationSender`s connect to a specified IP and port and can send `AnimationData` instances (as Maps) to the AnimatedLEDStripServer.

## Creating an `AnimationSender`
An `AnimationSender` is created by calling `AnimationSenderFactory.create()`. `create` takes three optional arguments:
- ipAddress: The IP that the client should connect to (defaults to 10.0.0.254)
- port: The port that the client should connect to (defaults to 5)
- connectAttemptLimit: Specify how many times the client should try to connect/reconnect to the server before giving up.

### Default `AnimationSender`
The `AnimationSenderFactory` object can store a reference to an `AnimationSender` to use as the default sender if no other sender is specified. This is used by the `AnimationData.send()` extension function ([see below](https://github.com/AnimatedLEDStrip/AnimatedLEDStripClient/wiki/_new#sending-data)). To specify an `AnimationSender` as the default sender, call `setAsDefaultSender()` on that instance.