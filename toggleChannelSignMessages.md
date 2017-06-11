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

* Enables sender signature on sent messages in the channel.  

  ```lua
  toggleChannelSignMessages(1234567890, 1)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* Disables sender signature on sent messages in the channel.  

  ```lua
  toggleChannelSignMessages(1234567890, 0)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```
