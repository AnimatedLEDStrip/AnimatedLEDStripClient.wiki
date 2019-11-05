## Creating an `AnimationSender`
An `AnimationSender` struct contains an `ip` field (type `string`) and a `port` field (type `int`).

```go
sender := AnimationSender{}
// or
sender := AnimationSender{
	ip:         "10.0.0.254",
	port:       5,
}
```

## Starting the `AnimationSender`
An `AnimationSender` is started by calling the `Start()` method on the instance.

## Stopping the `AnimationSender`
To stop the `AnimationSender`, call its `End()` method.

## Sending Data
An animation can be sent to the server by creating an instance of the `AnimationData` struct, then calling `SendAnimation` with the struct as the argument.

```go
color := ColorContainer{}
color.AddColor(0xFF)

data := AnimationData()        // Note that this is a function call 
                               // that returns an animationData struct pointer
data.AddColor(&color)

sender.SendAnimation(data)
```

## Receiving Data
Currently the Go library only supports sending data.