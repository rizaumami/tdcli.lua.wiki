Deletes channel along with all messages in corresponding chat.  

```lua
deleteChannel(channel_id)
```

Releases channel username and removes all members.  
Needs creator privileges in the channel.  
Channels with more than 1000 members can't be deleted.  


Option | Description
-------|------------
`channel_id` | Identifier of the channel.  

## Example

Deletes channel `1234567890`.

```lua
deleteChannel(1234567890)
```
