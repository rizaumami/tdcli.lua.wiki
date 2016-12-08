Deletes all messages in the chat.  

```lua
deleteChatHistory(chat_id, remove_from_chat_list)
```

Can't be used for channel chats.  

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`remove_from_chat_list` | Pass `true`, if chat should be removed from the chat list.  

## Example

```lua
deleteChatHistory(12345678, 1)
```
