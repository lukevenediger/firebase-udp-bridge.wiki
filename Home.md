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

#### Ping
Sent from the FUB to the client to determine if the client is online or offline. The packet
contains a sequence number which must be incremented and sent back in a Pong packet. If the client doesn't respond
within a timeout period, the FUB will flag client as offline.

Packet Type ID: 1

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|----
Type | 0 | 2 | 16-bit Integer | 1 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Sequence Number | 8 | 4 | 32-bit Integer |

#### Pong
Sent from the client to the FUB in response to a Ping, with the sequence number incremented by one.

Packet Type ID: 2

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 2 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Sequence Number | 8 | 4 | 32-bit Integer |

### Data Retrieval

#### Get
Retrieve a value from a path. The client supplies a request ID that is included in the response, so that he can link
the get request to the data response.

Packet Type ID: 3

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 3 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | A client-supplied request ID that will be included in the response from the FUB
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase

#### IntegerValue
An integer value sent from the FUB to the client.

Packet Type ID: 6

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 6 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 4 | 32-bit Integer | | The latest integer value

#### FloatValue
An integer value sent from the FUB to the client

Packet Type ID: 9

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 9 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 4 | 32-bit Float | | The latest float value

#### Subscribe
Subscribe to value changes on a node represented by a path. The client supplies a request ID that is included in the response, so that it can tie up the subscription to new event data.

Packet Type ID: 7

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 7 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | A client-supplied request ID that will be included in the response from the FUB
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase

#### Unsubscribe
Cancel a subscription to value change events.

Packet Type ID: 8

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 8 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Request ID | 8 | 4 | 32-bit Integer | | The Request ID of the subscription to cancel

### Data Updates

#### SetInteger
Set the integer value of the node represented by the Path.

Packet Type ID: 4

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 4 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Integer | | The new value to set

#### SetFloat
Set the float value of the node represented by the Path.

Packet Type ID: 5

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 5 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Float | | The new value to set

### Service Responses

#### Error
Sent from the FUB to the client, this packet describes an error event.

Packet Type ID: 5

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 5 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
ErrorCode | 8 | 4 | 32-bit Integer | | A predefined error code
DescriptionLength | 12 | 4 | 32-bit Integer | | Length of the description text
Description | 16 | ? | String | | The error description
