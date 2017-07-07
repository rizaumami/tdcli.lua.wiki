Returns information about one participant of the chat.  

```lua
getChatMember(chat_id, user_id)
``` 

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`user_id` | User identifier. 

## Example

* Returns information about user `133780085`, a member of `1234567890` chat.

  ```lua
  getChatMember(1234567890, 133780085)
  ```

  **Response**:
  ```js
  {
    ID = "ChatMember",
    bot_info_ = false,
    inviter_user_id_ = 133780085,
    join_date_ = 1497797123,
    status_ = {
      ID = "ChatMemberStatusMember"
    },
    user_id_ = 133780085
  }
  ```