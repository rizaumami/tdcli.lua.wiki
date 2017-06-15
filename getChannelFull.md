Returns full information about a channel by its identifier, cached for at most 1 minute.  

```lua
getChannelFull(channel_id)
```

Option | Description
-------|------------
`channel_id` | Channel identifier.  

## Example

* Get full information about `-1001006631380` channel.

  ```lua
  getChannelFull(-1001006631380)
  ```
  **Returns**:
  
  ```js
  {
    ID = "ChannelFull",
    about_ = "Things me think interesting.\n\nJoin Pegel Empire!\n- @pegel10N\n- @pegelaudio\n- @pegeldroid\n- @pegelEnglish\n- @pegelthinkpad\n- @pegelwindows\n- @pegelwrt\n- @tgramindo\n- PegeLinux: https://t.me/joinchat/AAAAAADqyq6uZsuRVG7wZQ",
    administrator_count_ = 0,
    can_get_members_ = false,
    can_set_username_ = false,
    channel_ = {
      ID = "Channel",
      anyone_can_invite_ = false,
      date_ = 1497538069,
      id_ = 1006631380,
      is_supergroup_ = false,
      is_verified_ = false,
      restriction_reason_ = false,
      sign_messages_ = false,
      status_ = {
        ID = "ChatMemberStatusMember"
      },
      username_ = "pegelinux"
    },
    invite_link_ = false,
    kicked_count_ = 0,
    member_count_ = 149,
    migrated_from_group_id_ = 0,
    migrated_from_max_message_id_ = 0,
    pinned_message_id_ = 0
  }
  ```

