# :information_source: Usage

# :hammer: API

## hera_com:send(Name, Seq, Values)/hera_com:send(Name, Seq, From, Values):
Sends a message to all the other devices of the form `{hera_data, Name, From, Seq, Values}` if From does not exist, it is replaced by node().

## hera_com:send_unicast(Name, Message, Type):
Sends a UDP message to the `Name` device. The type is the type of message to be sent. It can be 'UTF8' for a string message or 'Binary' for a binary message.

## hera_com:add_device(Name, Ip, Port):
Adds a device to the list of known devices. `Name` is the denominator of a device (usually an atom), `Ip` is the adress of the device in the form `'X.X.X.X'` and Port is the port on which the device is listening.
## hera_com:reset_devices():
Reset the list of registered devices.

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/hera/wiki/Hera-Data) | [:house:](https://github.com/Nicodaube/hera/wiki/Home) | [:arrow_forward: Next Page](https://github.com/Nicodaube/hera/wiki/Hera-Subscribe)
| --- | --- | ---