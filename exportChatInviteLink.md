Generates new chat invite link, previously generated link is revoked.  

```lua
exportChatInviteLink(chat_id)
```

Available for group and channel chats.  
Only creator of the chat can export chat invite link.  
The newly generated link will replace (revoke) the current invite link.

Option | Description
-------|------------
`chat_id` | Chat identifier.  

## Example

* Generates new chat invite link for `1234567890`.
 
  ```lua
  exportChatInviteLink(1234567890)
  ```
  **Response**:
  ```js
  {
    ID = "ChatInviteLink",
    invite_link_ = "https://t.me/joinchat/AAAAAEPfvW51xat27vi2-A"
  }
  ```
