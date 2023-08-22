### Requests

Web client <-> Server   | Body | Response          | Server <-> Debugger board | Response
------------------------|------|-------------------|---------------------------|---------
`GET /ack`              |      |                   | `A`                       | `+`
`GET /memory/{PAGE}`    |      | `[12, 34, ...]`   | `R {ADDR} 256`            | `+ 0b af`
`GET /code`             |      | `{ "src": "...:, "rom": [...], "status": 0, "stdout": "...", "stderr": "..." }`
`POST /memory/{ADDR}    | `[12, 34, ...]` |        | `W {ADDR} {DATA...}`      | `+`

