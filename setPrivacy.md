Changes privacy settings.  

```lua
setPrivacy(key, rules, user_ids)
```

Option | Description
-------|------------
`key` | Privacy `key`: `UserStatus` and `ChatInvite`.
`rules` | New privacy `rules`: `AllowAll`, `AllowContacts`, `AllowUsers` (`user_ids`), `DisallowAll`, `DisallowContacts`, and `DisallowUsers` (`user_ids`).    

## Example

```lua
setPrivacy(key, rules, user_ids)
```
