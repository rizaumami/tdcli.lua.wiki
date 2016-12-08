Returns information about channel members or kicked from channel users.  

```lua
getChannelMembers(channel_id, offset, filter, limit)
```

Can be used only if `channel_full` -> `can_get_members` == `true`.  

Option | Description
-------|------------
`channel_id` | Identifier of the channel.  
`filter` | Kind of channel users to return, defaults to `channelMembersRecent`.  
`offset` | Number of channel users to skip.  
`limit` | Maximum number of users be returned, can't be greater than 200.  

filter = Recent|Administrators|Kicked|Bots 

## Example

```lua
getChannelMembers(channel_id, offset, filter, limit)
```
