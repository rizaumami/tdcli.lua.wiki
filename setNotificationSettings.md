Changes notification settings for given scope.  

```lua
setNotificationSettings(scope, chat_id, mute_for, show_preview)
```

scope = Chat(chat_id)|PrivateChats|GroupChats|AllChats|  

Option | Description
-------|------------
`scope` | Scope to change notification settings.  
`notification_settings` | New notification settings for given scope.  

## Example

```lua
setNotificationSettings('Chat', 12345678, 20, 0)
```
