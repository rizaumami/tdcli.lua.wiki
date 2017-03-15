Imports chat invite link, adds current user to a chat if possible.  

```lua
importChatInviteLink(invite_link)
```

Member will not be added until chat state will be synchronized with the server.  
Member will not be added if application is killed before it can send request to the server.  

Option | Description
-------|------------
`invite_link` | Invite link to import. Should begin with "https://telegram.me/joinchat/".  

## Example

* Join chats which its invite link is https://telegram.me/joinchat/AAZTvzwRgCYrDGW9MXBhfg.

  ```lua
  importChatInviteLink('https://telegram.me/joinchat/AAZTvzwRgCYrDGW9MXBhfg')
  ```
