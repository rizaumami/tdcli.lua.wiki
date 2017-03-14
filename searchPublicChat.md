Searches public chat by its username.  

```lua
searchPublicChat(username)
```

Currently only private and channel chats can be public.  
Returns chat if found, otherwise some error is returned.  

Option | Description
-------|------------
`username` | Username to be resolved. 

## Example

* Search for @pegelinux public chat.

  ```lua
  searchPublicChat("pegelinux")
  ```
