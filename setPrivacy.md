Changes privacy settings.  

```lua
setPrivacy(key, rules, user_ids)
```

key = UserStatus|ChatInvite  
rules = AllowAll|AllowContacts|AllowUsers(user_ids)|DisallowAll|DisallowContacts|DisallowUsers(user_ids)  

Option | Description
-------|------------
`key` | Privacy `key`  
`rules` | New privacy `rules`  

## Example

```lua
setPrivacy(key, rules, user_ids)
```
