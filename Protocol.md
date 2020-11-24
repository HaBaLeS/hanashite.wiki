# TCP Connection
The Control Channel consists of a persistent TCP (TLS) Connection.

It uses Protobuf 3

One Message consists of 2 Protobuf Messages.

The First Message is a `StreamHeader` object. It has a fixed size of 10 byte. It contains the length of the following `HanMessage` and some magic bytes
```
StreamHeader {
  magic: 0x0008a71
  length: uint32
}
```
A `HanMessage` is a Wrapper for an actual message it only contains a message UUID and the actual Message. When ever there is a direct reply to a message the response message *must* send back the same UUID as the request had.


## Message Types
### Auth
Logs in to the server. The `AuthResult` tells you if it worked and gets you the connection UUID you need for the UDP Channel

### ChannelJoin
Joins a Channel. the `ChannelJoinResult` gives you the UUID of the channel and the success. The result is not really used ATM.

# UDP Connection

On UDP one datagram is always a complete message.
It also has a `StreamHeader` with the magic and length of the following Message. 
The Second Part of the Message is a `HanUdpMessage` This contains the UUID of the connection (you get it during AUTH), and then the specific Message

## Message Types
### PingPacket
An Empty message. It is used to keep the UDP forwarding alive and the Server uses the IP/Port from it to know where to send the packets. A client does not get any UPD packages before he sent at least one Ping to the server

### AudioPacket
Audio Data. This packet is forwarded to all users in the channel where a valid IP/Port endpoint was registered with a PingPacket

