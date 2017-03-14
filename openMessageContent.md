Message content is opened, for example the user has opened a photo, a video, a document, a location or a venue or have listened to an audio or a voice message.  

```lua
openMessageContent(chat_id, message_id)
```

Option | Description
-------|------------
`chat_id` | Chat identifier of the message.  
`message_id` | Identifier of the message with opened content.  

## Example

* Open message with id `212`

  ```lua
  openMessageContent(1234567890, 212)
  ```
