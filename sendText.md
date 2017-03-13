Sends a text message.  

```lua
sendText(chat_id, reply_to_message_id, disable_notification, from_background, reply_markup, text, disable_web_page_preview, parse_mode)  
```

Returns sent message.  
`UpdateChatTopMessage` will not be sent, so returned message should be used to update chat top message.  
 
Option | Description
-------|------------
`chat_id` | Chat to send message.  
`reply_to_message_id` | Identifier of a message to reply to or 0.  
`disable_notification` | Pass `true`, to disable notification about the message.  
`from_background` | Pass `true`, if the message is sent from background.  
`reply_markup` | Bots only. Markup for replying to message.  
`text` | Text to send.
`disable_web_page_preview` | Pass `true` to disable rich preview for link in the message text.  
`clear_draft` | Pass `true` if chat draft message should be deleted.
`entities` | Bold, Italic, Code, Pre, PreCode and `TextUrl` entities contained in the text. Non-bot users can't use `TextUrl` entities. Can't be used with non-null `parse_mode`.
`parse_mode` | Text parse mode, nullable. Can't be used along with entities.

## Example

* Send HTML formatted text message.

  ```lua
  sendText(1234567890, 0, 0, 1, nil, '<b>bold</b>\n<i>italic</i>\n<code>monospace</code>', 1, 'html')  
  ```

* Send Markdown formatted text message.

  ```lua
  sendText(1234567890, 0, 0, 1, nil, '*bold*\n_italic_\n`monospace`', 1, 'md')  
  ```

* Reply message 17.

  ```lua
  sendText(1234567890, 17, 0, 1, nil, 'Replied this message', 1, 'md')  
  ```
