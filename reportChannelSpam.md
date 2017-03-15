Reports some supergroup channel messages from a user as spam messages.  

```lua
reportChannelSpam(channel_id, user_id, message_ids)
```

Option | Description
-------|------------
`channel_id` | Channel identifier.  
`user_id` | User identifier.  
`message_ids` | Identifiers of messages sent in the supergroup by the user, the list should be non-empty.  

## Example

* Reports message `212`, `101`, and `666` sent by `133780085` in chat `1234567890` as spam.

  ```lua
  reportChannelSpam(1234567890, 133780085, {[0] = 212, 101, 666})
  ```
