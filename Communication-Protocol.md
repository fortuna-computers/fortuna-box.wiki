### Requests

PC client <-> PC server | PC server <-> Debugger board
------------------------|-----------------------------
{ "action": "ack" }     | A
{ "action": "memoryRead", "address": 0x1234, "count": 4 } | R 1234 4 |
{ "action": "memoryWrite", "address": 0x1234, "bytes": [0x12, 0x13, 0xaf, 0x24] } | W 1234 4 12 13 AF 24 |


### Responses

PC client <-> PC server | PC server <-> Debugger board
------------------------|-----------------------------
204                     | +
500 { "action": "memoryWrite", "failedAddress": 0x1235 } | x 1235 |
200 { "data": [0xab, 0xcd] } | + 2 ab cd

