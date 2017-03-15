Checks chat invite link for validness and returns information about the corresponding chat.  

```lua
checkChatInviteLink(invite_link)
```

**NOTE**: _Up until `telegram-cli-1222` will thrown an error for the new https://t.me link._

Option | Description
-------|------------
`invite_link` | Invite link to check. Should begin with "https://telegram.me/joinchat/".  

## Example

* Check if https://telegram.me/joinchat/Dsfyt127bjjhlljh124896rdwzAs is a valid invite link.

  ```lua
  checkChatInviteLink('https://telegram.me/joinchat/Dsfyt127bjjhlljh124896rdwzAs')
  ```
