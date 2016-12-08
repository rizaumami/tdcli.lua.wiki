Enables or disables sender signature on sent messages in the channel.  

```lua
toggleChannelInvites(channel_id, anyone_can_invite)
```

Needs creator privileges in the channel.  
Not available for supergroups.  

Option | Description
-------|------------
`channel_id` | Identifier of the channel.  
`sign_messages` | New value of `sign_messages`  

## Example

```lua
toggleChannelInvites(12345678, 1)
```
