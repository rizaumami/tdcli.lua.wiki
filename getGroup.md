Returns information about a group by its identifier, offline request if current user is not a bot.  

```lua
getGroup(group_id)
```

Option | Description
-------|------------
`group_id` | Group identifier.  

## Example

Returns information about group `1234567890`.

```lua
getGroup(1234567890)
```
**Response**:
```js
{
  ID = "Group",
  anyone_can_edit_ = false,
  id_ = 1234567890,
  is_active_ = true,
  member_count_ = 5,
  migrated_to_channel_id_ = 0,
  status_ = {
    ID = "ChatMemberStatusCreator"
  }
}
```

