# UDP Packet Protocol

Every packet starts with an 8 byte header which is a type, a version and the length of the payload

## Packet Header

Field Name | Index Position | No. Bytes | Data Type | Description
----|:----:|:----:|----|----
Type | 0 | 2 | 16-bit Integer | Indicates the message type, which helps decide how to process it
Version | 2 | 2 | 16-bit Integer | The message version
Length | 4 | 4 | 32-bit Integer | The total packet length

## Packets

### Ping [1]
Sent from the FUB to the client to determine if the client is online or offline. The packet
contains a sequence number which must be incremented and sent back in a Pong packet. If the client doesn't respond
within a timeout period, the FUB will flag client as offline.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|----
Type | 0 | 2 | 16-bit Integer | 1 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Sequence Number | 8 | 4 | 32-bit Integer |

### Pong [2]
Sent from the client to the FUB in response to a Ping, with the sequence number incremented by one.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 2 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Sequence Number | 8 | 4 | 32-bit Integer |

### Get [3]
Retrieve a value from a path. The client supplies a request ID that is included in the response, so that he can tie up

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 3 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | A client-supplied request ID that will be included in the response from the FUB
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase

### SetInteger [4]
Set the integer value of the node represented by the Path.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 4 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Integer | | The new value to set

### SetFloat [5]
Set the float value of the node represented by the Path.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 5 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Float | | The new value to set

### IntegerValue [6]
An integer value sent from the FUB to the client

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 6 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 4 | 32-bit Integer | | The latest integer value

