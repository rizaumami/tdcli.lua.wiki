Deletes messages.  

```lua
deleteMessages(chat_id, message_ids)
```

UpdateDeleteMessages will not be sent for messages deleted through that function.  

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`message_ids` | Identifiers of messages to delete.  

## Example

```lua
deleteMessages(12345678, {[0] = 212})
```

```lua
deleteMessages(12345678, {[0] = 212, 101})
```
