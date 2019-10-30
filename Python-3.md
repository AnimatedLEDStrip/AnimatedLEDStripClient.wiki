## Creating an `AnimationSender`
An `AnimationSender` is constructed with two arguments:
- `ip_address`: The IP address of the server (as a string)
- `port_num`: The port that the client should connect to (as an int)

```py
sender = AnimationSender("10.0.0.254", 5)
```

## Starting an `AnimationSender`
An `AnimationSender` is started by calling the `start()` method on the instance.

```py
sender.start()
```

## Stopping the `AnimationSender`
To stop the `AnimationSender`, call its `end()` method.

```py
sender.end()
```

## Sending Data
An animation can be sent to the server by creating an instance of the `AnimationData` class, then calling `send_animation()` with the instance as the argument.

```py
color = ColorContainer()
color.add_color(0xFF)

data = AnimationData()
data.add_color(color)
sender.send_animation(data)
```

## Receiving Data
Currently the Python library only supports sending data.