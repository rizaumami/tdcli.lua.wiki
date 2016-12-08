Changes status of the chat member, need appropriate privileges.  

```lua
changeChatMemberStatus(chat_id, user_id, status)
```

In channel chats, user will be added to chat members if he is yet not a member and there is less than 200 members in the channel.  
Status will not be changed until chat state will be synchronized with the server.  
Status will not be changed if application is killed before it can send request to the server.  

status = Creator|Editor|Moderator|Member|Left|Kicked  

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`user_id` | Identifier of the user to edit status, bots can be editors in the channel chats.  
`status` | New `status` of the member in the chat.  

## Example
```lua
changeChatMemberStatus(chat_id, user_id, status)
```
