Returns information about one participant of the chat.  

```lua
getChatMember(chat_id, user_id)
``` 

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`user_id` | User identifier. 

## Example

* Returns information about `133780085`, a member of `1234567890` chat.

  ```lua
  getChatMember(1234567890, 133780085)
  ```
