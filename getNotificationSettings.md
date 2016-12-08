Returns notification settings for given scope.  

```lua
getNotificationSettings(scope, chat_id)
```

scope = Chat(chat_id)|PrivateChats|GroupChats|AllChats|  

Option | Description
-------|------------
`scope` | Scope to return information about notification settings.  

## Example

```lua
getNotificationSettings('Chat', 12345678)
```
