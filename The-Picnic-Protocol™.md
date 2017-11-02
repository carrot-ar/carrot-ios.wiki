## Introduction

The Picnic Protocol™ describes a set of rules that enable multi-device AR experiences – it's the backbone of the Carrot framework. Essentially, it provides a way for devices to understand events that happen in foreign coordinate spaces. If a device understands events that happen in foreign coordinate spaces, it's able to re-render them locally in their own coordinate space and give users the illusion that they are interacting with the same physical objects.

## Creating/joining a session

The protocol's "handshake" begins by designating the first device to join the session as the **primary device**. The primary device has two responsibilities:

1. It must provide other devices a way to know that they are immediately next to it in physical space, which we'll refer to as the "immediate ping". On iOS, this is achieved by [broadcasting iBeacon signals from the primary device](https://developer.apple.com/documentation/corelocation/turning_an_ios_device_into_an_ibeacon).

2. It must let the Carrot server know what it's current position is (aka the current offset from it's origin) at the same moment that it pings a neighboring device that's immediately next to it in physical space. We'll refer to this as **T<sub>P</sub>**, or the primary device's transform. With ARKit, this is achieved by grabbing the [camera's transform](https://developer.apple.com/documentation/arkit/arcamera/2866108-transform).

The rest of the devices in a session are referred to as **secondary devices**. Secondary devices must acquire the "immediate ping" from the primary device and record their own current position at that moment, as well as let the server know about it. We refer to this as **T<sub>L</sub>**, or the local transform.

It's important to note that both **T<sub>P</sub>** and **T<sub>L</sub>** are the transforms of the devices at the moment the "immediate ping" is received. They are only calculated at that single moment in time.

[[resources/overview.png]]

With this information, we're able to convert between any two coordinate spaces in the network. The primary device acts as a bridge between the coordinate spaces of every device in the network. All of this conversion happens server-side, so clients only need to send locations in their own local coordinate spaces. All coordinates that they receive will also already be translated to their own local coordinate space.
 
## Message Details

**Initial Message**

When a client opens a connection to the Carrot WebSocket, the first message it receives is JSON of the following form:

```
{
  "token": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
  "primary_beacon": {
    "proximityUUID": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
    "major": "100",
    "minor": "100"
  }
}
```
- **token**: the UUID string identifying the client's session
- **primary_beacon**: the encoded [`CLBeaconRegion`](https://developer.apple.com/documentation/corelocation/clbeaconregion). (This key won't be present if the client is the "primary device")

**Transform Message**

When a secondary device receives the "immediate ping" from the primary device, it sends the following information to the server:

```
{
  "primary_beacon": "E621E1F8-C36C-495A-93FC-0C247A3E6E5F",
  "transform": {
    "x": "0.5",
    "y": "1",
    "z": "2"
  }
}
```
- **beacon_uuid**: the UUID of *the beacon they just ranged with*
- **transform**: the client's transform at the moment they received the immediate ping, aka **T<sub>L</sub>**

**Transform Request Message**

If the server would like to know any client's current transform, it can send the client a transform request message.

*more details on what this type of message looks like*.