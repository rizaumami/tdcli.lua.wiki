Sends notification about user activity in a chat.  

```lua
sendChatAction(chat_id, action, progress)
```

action = Typing|Cancel|RecordVideo|UploadVideo|RecordVoice|UploadVoice|UploadPhoto|UploadDocument|GeoLocation|ChooseContact|StartPlayGame  

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`action` | Action description.  

## Example

```lua
sendChatAction(12345678, 'Typing', 100)
```
