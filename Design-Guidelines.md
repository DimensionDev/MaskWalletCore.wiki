# Cross-platform
MaskWalletCore is born to be cross-platform. It supports JavaScript in both Node.js and Browser environments by using WebAssembly, Android, iOS, and any rust-compatible platforms. 

MaskWalletCore exposes **only 1 interface** (2 on some platforms for memory management) which requests and responses [Protobuf](https://developers.google.com/protocol-buffers) defined messages.

MaskWalletCore works as a stateless computing server. Applications need to provide all required data to MaskWalletCore when sending a request. For some "mutating" requests which modify the provided data, it is the users' responsibility to update their data with the modified one.