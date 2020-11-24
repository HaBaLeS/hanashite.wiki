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

