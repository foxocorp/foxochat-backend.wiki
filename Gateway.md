Production: `wss://gateway.foxogram.su`

Development: `wss://gateway.dev.foxogram.su`

# Opcodes (`op`)

- `0` - Dispatch
- `1` - Identify
- `2` - Hello
- `3` - Heartbeat
- `4` - Heartbeat ACK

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

# Error codes

- `4001` - Unauthorized 
- `4002` - Heartbeat Timeout

# Message structure

| Field | Description     |
|-------|-----------------|
| op    | Opcode          |
| d     | Data            |
| s     | Sequence number |
| t     | Event name      |

# Examples

Identify request:
```json
{
    "op": 1,
    "d": {
        "token": ""
    }
}
```

DTOs:

Hello:
```json
{
    "op": 2,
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