## Creating an `AnimationSender`
An `AnimationSender` is constructed with two arguments:
- `host`: The IP address of the server (as a c-style string)
- `port`: The port that the client should connect to (as an `int`)

```c++
AnimationSender sender("10.0.0.254", 5);
```

## Starting the `AnimationSender`
An `AnimationSender` is started by calling the `start()` method on the instance.
`start()` will return `0` if the connection is successful, `-1` if there is an error.

## Stopping the `AnimationSender`
To stop the `AnimationSender`, call its `end()` method.
`end()` will return `0` if the disconnection is successful, `-1` if there is an error.

## Sending Data
An animation can be sent to the server by creating an instance of the `AnimationData` struct, then calling `sendAnimation` with the struct as the argument.

```c++
ColorContainer color;
color.addColor(0xFF);

AnimationData data;
data.addColor(color);
sender.sendAnimation(data);
```

## Receiving Data
Currently the C++ library only supports sending data.