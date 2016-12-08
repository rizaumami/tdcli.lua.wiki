Creates new group chat and send corresponding `messageGroupChatCreate`, returns created chat.  

```lua
createNewGroupChat(user_ids, title)
```

Option | Description
-------|------------
`user_ids` | Identifiers of users to add to the group.  
`title` | Title of new group chat, 0-255 characters.  

## Example

Create "_Pos Ronda_" group and add `133780085` and `81680085` as its members.

```lua
createNewGroupChat({[0] = 133780085, 81680085}, title)
```
