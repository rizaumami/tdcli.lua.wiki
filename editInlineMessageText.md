Bots only.  
Edits text of an inline text or game message sent via bot.  

```lua
editInlineMessageText(inline_message_id, reply_markup, text, disable_web_page_preview)
```

Option | Description
-------|------------
`inline_message_id` | Inline message identifier.  
`reply_markup` | New message reply markup.  
`input_message_content` | New text content of the message. Should be of type `InputMessageText`.  

## Example

```lua
editInlineMessageText(inline_message_id, reply_markup, text, disable_web_page_preview)
```
