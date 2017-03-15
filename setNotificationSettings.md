Changes notification settings for given scope.  

```lua
setNotificationSettings(scope, chat_id, mute_for, show_preview)
```

Option | Description
-------|------------
`scope` | Scope to change notification settings. The scopes are `Chat` (`chat_id`), `PrivateChats`, `GroupChats`, and `AllChats`.
`chat_id` | Chat identifier.  
`mute_for` | Time left before notifications will be unmuted.
`show_preview` | Display message text/media in notification.

## Example

* Notification settings applied to `1234567890` chat.

  ```lua
  setNotificationSettings('Chat', 1234567890, 20, 0)
  ```

* Notification settings applied to all private chats.

  ```lua
  setNotificationSettings('Chat', nil, 20, 0)
  ```

* Notification settings applied to all group chats.

  ```lua
  setNotificationSettings('Chat', nil, 20, 0)
  ```

* Notification settings applied to all chats.

  ```lua
  setNotificationSettings('Chat', nil, 20, 0)
  ```
