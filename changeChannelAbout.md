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

* Changes information about the channel `1234567890` to "_My channel, my rules!_".

  ```lua
  changeChannelAbout(1234567890, 'My channel, my rules!')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```
