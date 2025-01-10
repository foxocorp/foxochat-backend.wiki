Production: `wss://gateway.foxogram.su`

Development: `wss://gateway.dev.foxogram.su`

# Opcodes (`op`)

- `0` - Dispatch
- `1` - Identify
- `2` - Hello
- `3` - Heartbeat
- `4` - Heartbeat ack

# Events (`t`)

- `MESSAGE_CREATE`
- `MESSAGE_UPDATE`
- `MESSAGE_DELETE`
- `CHANNEL_CREATE`
- `CHANNEL_UPDATE`
- `CHANNEL_DELETE`
- `MEMBER_ADD`
- `MEMBER_REMOVE`
- `MEMBER_UPDATE`

# Examples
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