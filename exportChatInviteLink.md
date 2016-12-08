Generates new chat invite link, previously generated link is revoked.  

```lua
exportChatInviteLink(chat_id)
```

Available for group and channel chats.  
Only creator of the chat can export chat invite link.  

Option | Description
-------|------------
`chat_id` | Chat identifier.  

## Example

```lua
exportChatInviteLink(1234567890)
```
