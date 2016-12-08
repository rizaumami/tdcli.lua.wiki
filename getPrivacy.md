Returns current privacy settings.  

```lua
getPrivacy(key)
```

Option | Description
-------|------------
`key` | Privacy `key`. The keys are `UserStatus` and `ChatInvite`.

## Example

```lua
getPrivacy('UserStatus')
```

```lua
getPrivacy('ChatInvite')
```
