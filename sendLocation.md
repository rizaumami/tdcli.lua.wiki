Send a geolocation message.

```lua
sendLocation(chat_id, reply_to_message_id, disable_notification, from_background, reply_markup, latitude, longitude)
```

Option | Description
-------|------------
`chat_id` | Chat to send message.  
`reply_to_message_id` | Identifier of a message to reply to or 0.  
`disable_notification` | Pass `true`, to disable notification about the message.  
`from_background` | Pass `true`, if the message is sent from background.  
`reply_markup` | Bots only. Markup for replying to message. 
`latitude` | Latitude of location in degrees as defined by sender 
`longitude` | Longitude of location in degrees as defined by sender

## Example

```lua
sendLocation(1234567890, 0, 0, 1, nil, -7.88393, 112.524)
```
