Returns information about a message.  

```lua
getMessage(chat_id, message_id)
```

Option | Description
-------|------------
`chat_id` | Identifier of the chat, message belongs to.  
`message_id` | Identifier of the message to get.  

## Example

* Returns information about message with id `212`.

  ```lua
  getMessage(1234567890, 212)
  ```
