Bots only.  
Edits message reply markup.  

```lua
editMessageReplyMarkup(inline_message_id, reply_markup, caption)
```

Returns edited message after edit is complete server side. 

Option | Description
-------|------------ 
`chat_id` | Chat the message belongs to.  
`message_id` | Identifier of the message.  
`reply_markup` | New message reply markup.  

## Example

```lua
editMessageReplyMarkup(inline_message_id, reply_markup, caption)
```
