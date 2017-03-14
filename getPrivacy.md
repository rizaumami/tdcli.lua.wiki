Returns current privacy settings.  

```lua
getPrivacy(key)
```

Option | Description
-------|------------
`key` | Privacy `key`. The keys are `UserStatus` and `ChatInvite`.

## Example

* Who can see your Last Seen time?

  ```lua
  getPrivacy('UserStatus')
  ```

* Who can add me to group chats?

  ```lua
  getPrivacy('ChatInvite')
  ```
