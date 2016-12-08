Creates new channel chat and send corresponding `messageChannelChatCreate`, returns created chat.  

```lua
createNewChannelChat(title, is_supergroup, about)
``` 

Option | Description
-------|------------
`title` | Title of new channel chat, 0-255 characters.  
`is_supergroup` | `true`, if supergroup chat should be created.  
`about` | Information `about` the channel, 0-255 characters. 

## Example

* Create super group  

```lua
createNewChannelChat('My Kewl SuperGroup', 1, 'My Supergroup, my rules')
```

* Create group

```lua
createNewChannelChat('My Kewl Group', 0, 'My Group, my rules')
```
