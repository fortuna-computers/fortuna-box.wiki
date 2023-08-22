### Requests

Web client <-> Server   | Response          | Server <-> Debugger board | Response
------------------------|-------------------|---------------------------|---------
GET /ack                |                   | A                         | +
GET /memory/{PAGE}      | [12, 34, ...]     | R                         | + 0b af
GET /code               | { "src": "...:, "rom": [...], "status": 0, "stdout": "...", "stderr": "..." } | - | -

