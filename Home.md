# Table of Contents

* [UDP Packet Protocol](#udp-packet-protocol) - Lists the packets sent to and from the FUB
* [Authentication](#authentication) - Describes how clients can authenticate with the FUB

# UDP Packet Protocol

Every packet starts with an 8 byte header which is a type, a version and the length of the payload

## Packet Header

Field Name | Index Position | No. Bytes | Data Type | Description
----|:----:|:----:|----|----
Packet Start | 0 | 1 | 8-bit Integer | Packet Start Character - 206
Type | 1 | 2 | 16-bit Integer | Indicates the message type, which helps decide how to process it
Version | 3 | 2 | 16-bit Integer | The message version
Length | 5 | 2 | 16-bit Integer | The total packet length

## Packets

Packet | ID | Direction | Purpose
----|:---:|----|----
[Ping](#ping) | 1 | FUB to Client | Used to check if the client is online
[Pong](#ping) | 2 | Client to FUB | Sent in response to a Ping
[Get](#get) | 3 | Client to FUB | Request a value at a Firebase node
[IntegerValue](#integervalue) | 4 | FUB to Client | The Integer value of a Firebase node
[FloatValue](#floatvalue) | 5 | FUB to Client | The Floating-point value of a Firebase node
[StringValue](#stringvalue) | 6 | FUB to Client | The string value of a Firebase node
[NullValue](#nullvalue) | 7 | FUB to Client | The non-existent value of a Firebase node
[Subscribe](#subscribe) | 8 | Client to FUB | Subscribe to value change events on a Firebase node
[Unsubscribe](#unsubscribe) | 9 | Client to FUB | Cancel a previous subscription
[SetInteger](#setinteger) | 10 | Client to FUB | Write an integer value to a Firebase node
[SetFloat](#setfloat) | 11 | Client to FUB | Write a floating-point value to a Firebase node
[SetString](#setstring) | 12 | Client to FUB | Write a string value to a Firebase node
[Error](#error) | 13 | FUB to Cient | Notify the client that an error occurred


### Presence Management

#### Ping
Sent from the FUB to the client to determine if the client is online or offline. The packet
contains a sequence number which must be incremented and sent back in a Pong packet. If the client doesn't respond
within a timeout period, the FUB will flag client as offline.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|----
Type | 0 | 2 | 16-bit Integer | 1 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Sequence Number | 8 | 4 | 32-bit Integer |

#### Pong
Sent from the client to the FUB in response to a Ping, with the sequence number incremented by one.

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

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 4 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 4 | 32-bit Integer | | The latest integer value


#### FloatValue
A floating-point value sent from the FUB to the client

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 5 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 4 | 32-bit Float | | The latest float value

#### StringValue
A string value sent from the FUB to the client

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 6 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
ValueLength | 12 | 4 | 32-bit Float | | The length of the string value
Value | 16 | ? | String | | The string value


#### NullValue
Indicates that a Firebase node is missing.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 7 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 8 |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to

#### BooleanValue
A boolean value sent from the FUB to the client

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 17 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | The request ID that this response is linked to
Value | 12 | 1 | 1-bit boolean value | | The latest boolean value

#### Subscribe
Subscribe to value changes on a node represented by a path. The client supplies a request ID that is included in the response, so that it can tie up the subscription to new event data.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 8 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
Request ID | 8 | 4 | 32-bit Integer | | A client-supplied request ID that will be included in the response from the FUB
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase


#### Unsubscribe
Cancel a subscription to value change events.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 9 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 4 |
Request ID | 8 | 4 | 32-bit Integer | | The Request ID of the subscription to cancel

### Data Updates

#### SetInteger
Set the integer value of the node represented by the Path.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 10 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Integer | | The new value to set


#### SetFloat
Set the float value of the node represented by the Path.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 11 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
Value | ? | 4 | 32-bit Float | | The new value to set


#### SetString
Set the string value of the node represented by the Path.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 12 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
PathLength | 8 | 4 | 32-bit Integer | | The length of the path string
Path | 12 | ? | String | | Path to the value node in Firebase
ValueLength | ? | 4 | 32-bit Float | | The length of the string value
Value | ? | ? | String | | The string value


### Service Responses

#### Error
Sent from the FUB to the client, this packet describes an error event.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 13 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
ErrorCode | 8 | 4 | 32-bit Integer | | A predefined error code
DescriptionLength | 12 | 4 | 32-bit Integer | | Length of the description text
Description | 16 | ? | String | | The error description

#### Authenticate
Sent from the client to the FUB, the device presents itself to the service
with a string-based unique ID.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 14 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer |  |
DeviceIDLength | 8 | 4 | 32-bit Integer | |
DeviceID | 12 | ? | String | | The device's unique ID (usually the MAC address)

#### SessionStart
Sent from the FUB to the client, in response to an Authenticate message, to give
the client his unique session UUID.

Field Name | Index Position | No. Bytes | Data Type | Preset Value | Description
----|:----:|:----:|----|:----:|---
Type | 0 | 2 | 16-bit Integer | 14 |
Version | 2 | 2 | 16-bit Integer | 1 |
Length | 4 | 4 | 32-bit Integer | 16 |
SessionID | 8 | 16 | 128-bit UUID | | The session ID for this device.

# Authentication
The FUB's authentication model requires that all connected devices present a unique ID before they are
allowed to access the system. This can be accompanied by an additional secret that is verified by the
FUB - it all depends on what the FUB is configured to accept. Once the device has been authenticated it
will be given a UUID representing the session.

## Anonymous Authentication
For now, only anonymous authentication is supported, mostly because I'm not certain about what kind of
security models would work.
