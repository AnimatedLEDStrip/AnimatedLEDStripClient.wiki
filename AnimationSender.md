An `AnimationSender` connects to a specified IP and port and can send `AnimationData` instances (as JSON representations of that instance) to the `AnimatedLEDStripServer` at that IP.

The sender includes features such as:
- Sending animations to the server
- Receiving data about running animations from the server*
- Receiving information about the strip the server is controlling*
- Callbacks for major events*

_* Not supported by all libraries_