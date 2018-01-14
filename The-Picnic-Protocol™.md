PATENT PENDING.

## Introduction

The Picnic Protocol™ (patent pending) describes a set of rules that enable multi-device AR experiences – it's the backbone of the Carrot framework. Essentially, it provides a way for devices to understand events that happen in foreign coordinate spaces. If a device understands events that happen in foreign coordinate spaces, it's able to re-render them locally in their own coordinate space and give users the illusion that they are interacting with the same physical objects.

## Creating/joining a session

The protocol's "handshake" begins by designating the first device to join the session as the **primary device**. The primary device has two responsibilities:

1. It must provide other devices a way to know that they are immediately next to it in physical space, which we'll refer to as the "immediate ping". On iOS, this is achieved by [broadcasting iBeacon signals from the primary device](https://developer.apple.com/documentation/corelocation/turning_an_ios_device_into_an_ibeacon). In the case of iBeacons, it must use the session token provided by the server in the initial message as its proximityUUID.

2. It must let the Carrot server know what it's current position is (aka the current offset from it's origin) at the same moment that it pings a neighboring device that's immediately next to it in physical space. We'll refer to this as **T<sub>P</sub>**, or the primary device's transform. With ARKit, this is achieved by grabbing the [camera's transform](https://developer.apple.com/documentation/arkit/arcamera/2866108-transform).

The rest of the devices in a session are referred to as **secondary devices**. Secondary devices must acquire the "immediate ping" from the primary device and record their own current position at that moment, as well as let the server know about it. We refer to this as **T<sub>L</sub>**, or the local transform.

It's important to note that both **T<sub>P</sub>** and **T<sub>L</sub>** are the transforms of the devices at the moment the "immediate ping" is received. They are only calculated at that single moment in time.

[[resources/overview.png]]

We now have a way to convert from a point in a secondary device's origin to a point in the primary device's origin:

**O<sub>P</sub>** = **O<sub>L</sub>** + **T<sub>L</sub>** - **T<sub>P</sub>**

**O<sub>P</sub>** is the primary device's origin _in the secondary device's coordinate space_. Now, let's say that the event happened at some point **E<sub>L</sub>**. For the primary device to render the same event, it needs **E<sub>L</sub>** in it's own coordinate space, which we'll call **E<sub>P</sub>**. The math follows that:

**E<sub>P</sub>** = **E<sub>L</sub>** - **O<sub>P</sub>**

With this information, we're able to convert between any two coordinate spaces in the network. The primary device acts as a bridge between the coordinate spaces of every device in the network. **All of this math happens server-side, so clients only need to send locations in their own local coordinate spaces.** All coordinates that they receive will also already be translated to their own local coordinate space.
 
## Message Details

**General Message Structure**

Every message is required to be of the following structure:

```
{
  session_token: "E621E1F8-C36C-495A-93FC-0C247A3E6E5F";
  endpoint: "print_foo_param";
  payload: {
    offset: {
      x: 3;
      y: 1;
      z: 4;
    },
    params: {
      foo: "bar"
    };
  };
}
```
- **session_token**: the UUID string identifying the client's session
- **endpoint**: the desired endpoint (the server uses this to direct messages to the proper controller)
- **payload**: the message-specific information
  * **offset**: an optional point in 3D space
  * **params**: an optional dictionary with whatever keys/values you see fit (see [`Message<T>`](https://github.com/carrot-ar/carrot-ios/blob/master/Carrot/Networking/Messages/Message.swift#L13) for details)

The only difference between all messages passed is that some keys may or may not be present based on the type of message that's sent. Notice how the following messages are of the same general form but have some key missing.

**Initial Message**

When a client opens a connection to the Carrot WebSocket, the first message it receives is of the following form:

```
{
  session_token: "E621E1F8-C36C-495A-93FC-0C247A3E6E5F";
  endpoint: "carrot_beacon";
  payload: {
    params: {
      identifier = "com.Carrot.PrimaryBeacon";
      uuid = "E621E1F8-C36C-495A-93FC-0C247A3E6E5F";
    };
  };
}
```
- **params**:
  * if the recipient is the primary device, the `uuid` is same as `session_token` and the client should broadcast iBeacon signals
  * if the recipient is **not** the primary device: the `uuid` is another that of the primary device, and the client should monitor for iBeacon signals from this device

**Transform Message**

When a secondary device receives the "immediate ping" from the primary device, it sends the following information to the server:

```
{
  session_token: "E621E1F8-C36C-495A-93FC-0C247A3E6E5F";
  endpoint: "carrot.transform";
  payload" {
    offset: {
      x: 3;
      y: 1;
      z: 4;
    };
  };
}
```
- **offset**: the client's transform at the moment they received the immediate ping, **T<sub>L</sub>**