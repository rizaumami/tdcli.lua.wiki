Send a voice message.

```lua
sendVoice(chat_id, reply_to_message_id, disable_notification, from_background, reply_markup, voice, duration, waveform, caption)  
```

Option | Description
-------|------------
`chat_id` | Chat to send message.  
`reply_to_message_id` | Identifier of a message to reply to or 0.  
`disable_notification` | Pass `true`, to disable notification about the message.  
`from_background` | Pass `true`, if the message is sent from background.  
`reply_markup` | Bots only. Markup for replying to message. 
`voice` | Voice file to send. 
`duration` | Duration of voice in seconds.
`waveform` | Waveform representation of the voice in 5-bit format. 
`caption` | Voice caption, 0-200 characters.

## Example

* Send voice message from a message with `id` `212`.

  ```lua
  sendVoice(1234567890, 0, 0, 1, nil, 212, nil, nil, 'The voice.')
  ```

* Send voice message by its `persistent_id`.

  ```lua
  sendVoice(1234567890, 0, 0, 1, nil, 'AwADBQADAgAD89svB5Wbwx4qKGi9Ag')
  ```
