Messages are viewed by the user.  

```lua
viewMessages(chat_id, message_ids)
```

Many useful activities depends on message being viewed. For example, marking messages as read, incrementing of view counter, updating of view counter, removing of deleted messages in channels.  

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`message_ids` | Identifiers of viewed messages.  

## Example

```lua
viewMessages(1234567890, {[0] = 212})
```

```lua
viewMessages(1234567890, {[0] = 212, 101, 666})
```
