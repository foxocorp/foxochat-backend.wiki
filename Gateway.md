Production: `wss://gateway.foxogram.su`

Development: `wss://gateway.dev.foxogram.su`

Request message structure:
```json
{
    "op": 0,
    "d": {} 
}
```

Identify request:
```json
{
    "op": 0,
    "d": {
        "token": ""
    }
}
```

DTOs:

Hello:
```json
{
    "op": 1,
    "heartbeat_interval": 30000
}
```

Message:
```json
{
    "op": 0,
    "d": {
        // Message DTO
    },
    "s": 0,
    "t": "MESSAGE_CREATE"
}
```