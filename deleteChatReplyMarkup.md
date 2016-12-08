Deletes default reply markup from chat.  

```lua
deleteChatReplyMarkup(chat_id, message_id)
```

This method needs to be called after one-time keyboard or ForceReply reply markup has been used.  
UpdateChatReplyMarkup will be send if reply markup will be changed.  

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`message_id` | Message identifier of used keyboard.  

## Example

```lua
deleteChatReplyMarkup(1234567890, 212)
```
