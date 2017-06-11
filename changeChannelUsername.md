Changes username of the channel.  

```lua
changeChannelUsername(channel_id, username)
```
 
Needs creator privileges in the channel.  

Option | Description
-------|------------
`channel_id` | Identifier of the channel.  
`username` | New value of `username`. Use empty string to remove `username`. 

## Example

* Change channel `1234567890` username to `foulchan`.  

  ```lua
  changeChannelUsername(1234567890, 'foulchan')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* Remove channel `1234567890` username.  

  ```lua
  changeChannelUsername(1234567890, '')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```
