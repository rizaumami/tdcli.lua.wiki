Creates new group chat and send corresponding `messageGroupChatCreate`, returns created chat.  

```lua
createNewGroupChat(user_ids, title)
```

Option | Description
-------|------------
`user_ids` | Identifiers of users to add to the group.  
`title` | Title of new group chat, 0-255 characters.  

## Example

```lua
createNewGroupChat(user_ids, title)
```
