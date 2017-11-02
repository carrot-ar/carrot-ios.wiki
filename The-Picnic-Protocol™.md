## Introduction

The Picnic Protocol™ describes a set of rules that enable multi-device AR experiences – it's the backbone of the Carrot framework. Essentially, it provides a way for devices to understand events that happen in foreign coordinate spaces. If a device understands events that happen in foreign coordinate spaces, it's able to re-render them locally in their own coordinate space and give users the illusion that they are interacting with the same physical objects.

## Creating/joining a session

The protocol's "handshake" begins by designating the first device to join the session as the **primary device**. The primary device has two responsibilities:

1. It must provide other devices a way to know that they are immediately next to it in physical space, which we'll refer to as the "immediate ping". On iOS, this is achieved by [broadcasting iBeacon signals from the primary device](https://developer.apple.com/documentation/corelocation/turning_an_ios_device_into_an_ibeacon). In the case of iBeacons, it must use the session token provided by the server in the initial message as its proximityUUID.

2. It must let the Carrot server know what it's current position is (aka the current offset from it's origin) at the same moment that it pings a neighboring device that's immediately next to it in physical space. We'll refer to this as **T<sub>P</sub>**, or the primary device's transform. With ARKit, this is achieved by grabbing the [camera's transform](https://developer.apple.com/documentation/arkit/arcamera/2866108-transform).

The rest of the devices in a session are referred to as **secondary devices**. Secondary devices must acquire the "immediate ping" from the primary device and record their own current position at that moment, as well as let the server know about it. We refer to this as **T<sub>L</sub>**, or the local transform.

It's important to note that both **T<sub>P</sub>** and **T<sub>L</sub>** are the transforms of the devices at the moment the "immediate ping" is received. They are only calculated at that single moment in time.

[[resources/overview.png]]

We now have a way to convert from a point in a secondary device's origin to a point in the primary device's origin:

**O<sub>P</sub>** = **O<sub>L</sub>** + **T<sub>L</sub>** + **T<sub>P</sub>**

With this information, we're able to convert between any two coordinate spaces in the network. The primary device acts as a bridge between the coordinate spaces of every device in the network. **All of this conversion happens server-side, so clients only need to send locations in their own local coordinate spaces.** All coordinates that they receive will also already be translated to their own local coordinate space.
 
## Message Details

**Initial Message**

When a client opens a connection to the Carrot WebSocket, the first message it receives of the following form:

```
{
  "session_token": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
  "primary_device": {
    "proximityUUID": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
    "major": "100",
    "minor": "100"
  }
}
```
- **session_token**: the UUID string identifying the client's session
- **primary_device**: the encoded [`CLBeaconRegion`](https://developer.apple.com/documentation/corelocation/clbeaconregion). (This key won't be present if the client in question is the "primary device")

**Transform Message**

When a secondary device receives the "immediate ping" from the primary device, it sends the following information to the server:

```
{
  "primary_device": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
  "transform": {
    "x": "0.5",
    "y": "1",
    "z": "2"
  }
}
```
- **primary_device**: the UUID of the beacon the client just received the immediate ping from
- **transform**: the client's transform at the moment they received the immediate ping, **T<sub>L</sub>**

**General Message Structure**

Once a client is authenticated, all subsequent messages are required to be of the following structure:

```
{
  "session_token": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
  "endpoint": "print_foo_param",
  "payload": {
    "offset": {
      "x": 3,
      "y": 1,
      "z": 4
    },
    "params": {
      "foo": "bar"
    }
  }
}
```
- **session_token**: the UUID string identifying the client's session
- **endpoint**: the desired endpoint (the server uses this to direct messages to the proper controller)
- **payload**: the message-specific information
  * **offset**: an optional point in 3D space
  * **params**: a dictionary with whatever keys/values you see fit (see [`Message<T>`](https://github.com/carrot-ar/carrot-ios/blob/master/Carrot/Networking/Messages/Message.swift#L13) for details)

**Transform Request Message**

If the server would like to know any client's current transform, it can send the client a transform request message. This message takes the form of a general message, but has an endpoint of `"carrot_transform_request"`. **This endpoint is reserved for use by Carrot**. The message will look like this:

```
{
  "session_token": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
  "endpoint": "carrot_transform_request",
  "payload": {
    "params": {
      "value": "transform_request"
    }
  }
}
```

The client will then respond with the following:

```
{
  "session_token": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
  "endpoint": "carrot_transform_request",
  "payload": {
    "offset": {
      "x": 1,
      "y": 5,
      "z": 6
    },
    "params": {
      "value": "transform_request"
    }
  }
}
```
In this case, `offset` is their current transform in physical space. This message will typically be received by primary devices when the server asks them to provide their current transform, in which case `offset` is **T<sub>P</sub>**.