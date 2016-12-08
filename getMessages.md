Returns information about messages.  

```lua
getMessages(chat_id, message_ids)
```

If message is not found, returns null on the corresponding position of the result.  

Option | Description
-------|------------
`chat_id` | Identifier of the chat, messages belongs to.  
`message_ids` | Identifiers of the messages to get.  

## Example

```lua
getMessages(12345678, {[0] = 212, 101, 666})
```
