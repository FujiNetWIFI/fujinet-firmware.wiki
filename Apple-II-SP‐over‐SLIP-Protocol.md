The *SmartPort over Serial Line Internet Protocol* (SP-over-SLIP) can be used on any medium providing a transparent, duplex, lossless byte stream. Examples are a TCP connection or a USB CDC-ACM connection.

SP-over-SLIP is related to the Apple II *Protocol Converter Bus* (CBus) protocol. From a high-level perspective it transports almost the same data as the CBus, but the actual coding of the data is pretty different. The primary difference in the transported data results from the fact that SP-over-SLIP runs on a point-to-point connection while the CBus protocol runs - nomen est omen - on a bus.

SP-over-SLIP strictly consists of request/response packets. Every packet is encapsulated in a [SLIP](https://en.wikipedia.org/wiki/Serial_Line_Internet_Protocol) frame for two reasons:

1. There are variable length packets. SLIP frames serve as delimiter.
2. USB full speed has a maximum packet size of 64 bytes, so a request/response packets may span several USB packets. SLIP allows to detect a partially received request/response packet. 

Every request/response packet starts with a Request Sequence Number. This allows to make sure that a received response is actually the expected response (and not one left over in one of the numerous TCP or USB related buffers).

### Status Request

| Size  | Content                 |
|:-----:|-------------------------|
|   1   | Request Sequence Number |
|   1   | Command Number ($00)    |
|   1   | SmartPort Unit Number   |
|   1   | Status Code ($00)       |

### Status Response

| Size  | Content                             |
|:-----:|-------------------------------------|
|   1   | Request Sequence Number             |
|   1   | Status                              |
|  [3]  | Number of Blocks (if Status == $00) |

### ReadBlock Request

| Size  | Content                 |
|:-----:|-------------------------|
|   1   | Request Sequence Number |
|   1   | Command Number ($01)    |
|   1   | SmartPort Unit Number   |
|   3   | Block number            |

### ReadBlock Response

| Size  | Content                       |
|:-----:|-------------------------------|
|   1   | Request Sequence Number       |
|   1   | Status                        |
| [512] | Block data (if Status == $00) |

### WriteBlock Request

| Size  | Content                 |
|:-----:|-------------------------|
|   1   | Request Sequence Number |
|   1   | Command Number ($02)    |
|   1   | SmartPort Unit Number   |
|   3   | Block number            |
|  512  | Block data              |

### WriteBlock Response

| Size  | Content                 |
|:-----:|-------------------------|
|   1   | Request Sequence Number |
|   1   | Status                  |
