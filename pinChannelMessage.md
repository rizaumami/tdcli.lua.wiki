Pins a message in a supergroup channel chat.  

```lua
pinChannelMessage(channel_id, message_id, disable_notification)
```

Needs editor privileges in the channel.  

Option | Description
-------|------------
`channel_id` | Identifier of the channel.  
`message_id` | Identifier of the new pinned message.  
`disable_notification` | `true`, if there should be no notification about the pinned message.  

## Example

```lua
pinChannelMessage(1234567890, 212, 0)
```

**Response**:
```js
{
  ID = "Ok"
}
```
