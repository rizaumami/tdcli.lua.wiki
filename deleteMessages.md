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

* Deletes message with id `212`.

  ```lua
  deleteMessages(1234567890, {[0] = 212})
  ```

* Deletes messages number `212` and `101`.

  ```lua
  deleteMessages(1234567890, {[0] = 212, 101})
  ```
