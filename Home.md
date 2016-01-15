# UDP Packet Protocol

Every packet starts with an 8 byte header which is a type, a version and the length of the payload

## Packet Header

Field Name | Index Position | No. Bytes | Data Type | Description
----|:----:|:----:|----|----
Type | 0 | 2 | 16-bit Integer | Indicates the message type, which helps decide how to process it
Version | 2 | 2 | 16-bit Integer | The message version
Length | 4 | 4 | 32-bit Integer | The total packet length

## Packets

### Presence Management

#### Ping [1]
Sent from the FUB to the client to determine if the client is online or offline. The packet
contains a sequence number which must be incremented and sent back in a Pong packet. If the client doesn't respond
within a timeout period, the FUB will flag client as offline.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|----
Type | 0 | 2 | 16-bit Integer | 1 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Sequence Number | 8 | 4 | 32-bit Integer |

#### Pong [2]
Sent from the client to the FUB in response to a Ping, with the sequence number incremented by one.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 2 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Sequence Number | 8 | 4 | 32-bit Integer |

### Data Retrieval

#### Get [3]
Retrieve a value from a path. The client supplies a request ID that is included in the response, so that he can link
the get request to the data response.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 3 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | A client-supplied request ID that will be included in the response from the FUB
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase

#### IntegerValue [6]
An integer value sent from the FUB to the client

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 6 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 4 | 32-bit Integer | | The latest integer value

#### FloatValue [9]
An integer value sent from the FUB to the client

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 9 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 4 | 32-bit Float | | The latest float value

#### Subscribe [7]
Subscribe to value changes on a node represented by a path. The client supplies a request ID that is included in the response, so that he can tie up the subscription to new event data.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 7 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | A client-supplied request ID that will be included in the response from the FUB
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase

#### Unsubscribe [8]
Cancel a subscription to value change events.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 8 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Request ID | 8 | 4 | 32-bit Integer | | The Request ID of the subscription to cancel

### Data Updates

#### SetInteger [4]
Set the integer value of the node represented by the Path.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 4 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Integer | | The new value to set

#### SetFloat [5]
Set the float value of the node represented by the Path.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 5 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Float | | The new value to set

### Service Responses

#### Error [9]
Sent from the FUB to the client, this packet describes an error event.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 5 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
ErrorCode | 8 | 4 | 32-bit Integer | | A predefined error code
DescriptionLength | 12 | 4 | 32-bit Integer | | Length of the description text
Description | 16 | ? | String | | The error description
