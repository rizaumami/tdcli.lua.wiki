Send a document message.

```lua
sendDocument(chat_id, reply_to_message_id, disable_notification, from_background, reply_markup, document, caption)
```

Option | Description
-------|------------
`chat_id` | Chat to send message.  
`reply_to_message_id` | Identifier of a message to reply to or 0.  
`disable_notification` | Pass `true`, to disable notification about the message.  
`from_background` | Pass `true`, if the message is sent from background.  
`reply_markup` | Bots only. Markup for replying to message. 
`document` | Document to send
`thumb` | Document thumb, if available 
`caption` | Document caption, 0-200 characters

## Example

* Send document message from a message with `id` 212.

```lua
sendDocument(1234567890, 0, 0, 1, nil, 212, 'This is a document.')
```

* Send document message from a local file.

```lua
sendDocument(1234567890, 0, 0, 1, nil, '/tmp/anu.lua')
```
