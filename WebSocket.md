URL: `wss://gateway.dev.foxogram.su`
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
    "op": 10,
    "recipients": [],
    "data": {
        // Message DTO
    }
}
```