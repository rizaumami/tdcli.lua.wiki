Returns notification settings for given scope.  

```lua
getNotificationSettings(scope, chat_id)
```

scope = `Chat`(chat_id) | `PrivateChats` | `GroupChats` | `AllChats`  

Option | Description
-------|------------
`scope` | Scope to return information about notification settings. The scope is `Chat`(`chat_id`), `PrivateChats`, `GroupChats`, and `AllChats`.

## Example

* Notification settings applied to particular chat `1234567890`.

  ```lua
  getNotificationSettings('Chat', 1234567890)
  ```

* Notification settings applied to all private chats.

  ```lua
  getNotificationSettings('PrivateChats')
  ```

* Notification settings applied to all group chats.

  ```lua
  getNotificationSettings('GroupChats')
  ```

* NNotification settings applied to all chats.

  ```lua
  getNotificationSettings('AllChats')
  ```
