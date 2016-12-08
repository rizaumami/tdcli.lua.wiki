Changes information about the channel.  

```lua
changeChannelAbout(channel_id, about)
```

Needs creator privileges in the broadcast channel or editor privileges in the supergroup channel.  

Option | Description
-------|------------
`channel_id` | Identifier of the channel.  
`about` | New value of `about`, 0-255 characters. 

## Example

```lua
changeChannelAbout(12345678, 'My channel, my rules!')
```
