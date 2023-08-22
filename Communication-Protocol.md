### Requests

Web client <-> Server   | Request Body | Response          | Server <-> Debugger board | Response
------------------------|--------------|-------------------|---------------------------|---------
`GET /ack`              |              |                   | `A`                       | `+`
`GET /memory/{PAGE}`    |              | `[12, 34, ...]`   | `R {ADDR} 256`            | `+ 0b af`
`GET /code`             |              | `{ "src": "...:, "rom": [...], "status": 0, "stdout": "...", "stderr": "..." }`
`POST /memory/{ADDR}    | `[12, 34, ...]` |                | `W {ADDR} {DATA...}`      | `+`
`POST /post`            |              | [{ test: "...", response: true }, ...] | `P`  | `+ a+ b- c+ ...`
`POST /step-cycle`      |              | `{ "data", 0, "addr": 12, "m1": true, ... } | `s` | `+ 0 12 1 0 1 ...`


