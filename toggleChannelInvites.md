Gives or revokes right to invite new members to all current members of the channel.  

```lua
toggleChannelInvites(channel_id, anyone_can_invite)
```

Needs creator privileges in the channel.  
Available only for supergroups.  

Option | Description
-------|------------
`channel_id` | Identifier of the channel.  
`anyone_can_invite` | New value of `anyone_can_invite`.  

## Example

* Gives right to invite new members to all current members of the supergroup.  

  ```lua
  toggleChannelInvites(1234567890, 1)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* Revokes right to invite new members to all current members of the supergroup.  

  ```lua
  toggleChannelInvites(1234567890, 0)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```
