# Control Channel Protocol

The Control Channel consists of a persistent TCP (TLS) Connection. On it Messages are exchanged between Server and Clients.

These Messages follow the following simple Structure

Numbers always follow the BigEndian
## Message Structure
* Byte 0-1 : Magic bytes `0x8A 0x71` (see [here](https://codepoints.net/U+8A71))
* Byte 2-5 : 32 bit Unsigned Integer of the message size, starting from Byte 0 (meaning it includes the magic number and the size itself)
* Byte 6-7 : Message type, it is a 16 bit unsigned integer that denotes the type of the message
* Byte 8-?? : The Payload of the message. The structure differs for each Message type.

## Payload Structure
The Payload can contain the following Elements:
* signed/unsigned 8 bit number
* signed/unsigned 16 bit number
* signed/unsigned 32 bit number
* utf8 String. unsigned 16 bit number containing the length of the string and then the utf8 encoded string (no terminating 0)
* blob. unsigned 16 bit number containing the length of the blob data, and then the data.


## Question
* Encoding for String/Blob could use the UTF-8 style number encoding (see [here](https://en.wikipedia.org/wiki/UTF-8#Encoding)) for the length of the data. This would make it more flexible and future proof. but is it really necessary ?
* Same Encoding could be used for message size
