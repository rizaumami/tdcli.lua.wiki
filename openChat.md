Chat is opened by the user.  

```lua
openChat(chat_id)
```

Many useful activities depends on chat being opened or closed. For example, in channels all updates are received only for opened chats.  

Option | Description
-------|------------
`chat_id` | Chat identifier.  

## Example

```lua
openChat(1234567890)
```
