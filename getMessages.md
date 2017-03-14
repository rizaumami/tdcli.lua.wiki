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

* Returns information about messages with ids `212`, `101`, and `666`.

  ```lua
  getMessages(1234567890, {[0] = 212, 101, 666})
  ```
