Production: `wss://gateway.foxogram.su`

Development: `wss://gateway.dev.foxogram.su`

Request message structure:
```json
{
    "op": 0,
    "d": {} 
}
```

Authentication request:
```json
{
    "op": 0,
    "d": {
        "token": ""
    }
}
```

DTOs:

OK:
```json
{
    "op": 1,
    "ok": true
}
```

Message:
```json
{
    "op": 40,
    "recipients": [], // optional
    "data": {
        // Message DTO
    }
}
```

Error:
```json
{
    "op": 90,
    "m": "You need to authorize first"
}
```