The `AnimationSenderFactory` object is used to create [`AnimationSender`](AnimationSender) instances.

## Creating an `AnimationSender`
An `AnimationSender` is created by calling `AnimationSenderFactory.create()`. `create` takes three optional arguments:
- ipAddress: The IP that the client should connect to (defaults to 10.0.0.254)
- port: The port that the client should connect to (defaults to 5)
- connectAttemptLimit: Specify how many times the client should try to connect/reconnect to the server before giving up (defaults to 5)

### Default `AnimationSender`
The `AnimationSenderFactory` object can store a reference to an `AnimationSender` to use as the default sender if no other sender is specified. This is used by the [`AnimationData.send()`](AnimationSender#sending-data) extension function. To specify an `AnimationSender` as the default sender, call `setAsDefaultSender()` on that instance.