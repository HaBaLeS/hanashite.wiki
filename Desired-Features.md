## In Scope
* Audio Communication
  * HD Audio
* End to End Encryption
* 1 on 1 Communication
* Room based Communication
* Simple Open Protocol
  * Straight forward approach
  * Write Your own client aproach
  * Sample Libraries in Rust (and Go?)

## Out of Scope
* Chat Messages
* Nice UI
* Peer-To-Peer Communication

## Design Decisions
* Opus Codec
* Do not use (S|Z)RTC
* Do not use C/C++ where possible
  * Use languages without Memory corruptions where possible
* Server based Communication
  * Server must be trusted. It is responsible for Key Management/Distribution
  * Server is a simple room based packet forwarder