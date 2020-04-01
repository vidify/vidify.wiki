The external player defines a public model to follow to communicate with other devices. That way, anyone can implement their own app or program to display the videos. Here's a more detailed description of how to do so:

## Establishing the connection
To connect the devices, a [DNS-based Service Discovery (DNS-SD)](https://en.wikipedia.org/wiki/Zero-configuration_networking#DNS-SD) mechanism is used. The Vidify server will register itself in the network, and anyone inside it will be able to connect to it.

This protocol requires defining a service name and a service type. They will always be `vidify - xxxx`, and `_vidify._tcp.`, respectively. The service name can include a brief description about the device (`xxxx`), but must always have an identifiable keyword (`vidify`).

The DNS-SD registration will also include the following details about the Vidify server in its metadata:

```
id: "vidify"
version: "X.Y.Z"
os: "LINUX", "WINDOWS", "MACOS" or "BSD"
api: "MPRIS_LINUX", "SPOTIFY_WEB"...
```

The provided version name should be checked inside the implementation in order to make sure that the connection is compatible. For example, Vidify 2.3.0 may not be compatible with your latest implementation version, so you shouldn't try to connect to it in the first place.

The Vidify server is able to handle multiple connections at once, so you should take that in mind when developing your implementation.

## Connection acknowledgement
To establish a connection between a Vidify server and an app, there must first take place a confirmation. The app will send its own version, along with some additional data, in order to make sure that both are compatible. These are the defined fields for the initial message:

```
{
    'id': 'com.glowapps.vidify',
    'version'?: '0.3.2'  # optional
}
```

The ID is always required. The server's data is already provided in the NSD attributes. That way, if they are incompatible, there's no need to connect them in the first place. The server will reply with the following structure:

```
{
    'success': false,
    'error_msg': 'The version 0.2.3 is incompatible ...'  # optional
}
```

## Communication
The protocol is based on JSON messages

```
{
    'url': 'https://youtube.com/...',
    'relative_pos': -1200,  # optional
    'absolute_pos': 4000,  # optional
    'is_playing': true  # optional
}
```

`url` is a mandatory field that indicates in respect to what video the update is being sent. The client will compare it to the currently playing video. If it's the same, it will just update it. Otherwise, a new video will startplaying with the indicated properties.

The position field can be indicated as relative or absolute to the current status to the video. If both are provided, the absolute position has priority over the relative.

