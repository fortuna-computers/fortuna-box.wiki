### Requests

PC client <-> PC server | PC server <-> Debugger board
------------------------|-----------------------------
{ "action": "ack" }     | A
{ "action": "post" }    | P
{ "action": "memoryRead", "address": 0x1234, "count": 4 } | R 1234 4 |
{ "action": "memoryWrite", "address": 0x1234, "bytes": [0x12, 0x13, 0xaf, 0x24] } | W 1234 4 12 13 AF 24 |


### Responses

Description | PC client <-> PC server | PC server <-> Debugger board
------------|------------------------|-----------------------------
Ok          |204                     | +
Error writing memory | 500 { "failedAddress": 0x1235 } | - 1235 |
Successful memory read | 200 { "data": [0xab, 0xcd] } | + 2 ab cd
Test results success | 200 { "test1": true, ... } | + +a ...
Test results success | 500 { "test1": false, ... } | - -a ...