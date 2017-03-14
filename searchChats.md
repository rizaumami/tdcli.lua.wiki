Searches for specified query in the title and username of known chats, offline request.  

```lua
searchChats(query, limit)
```

Returns chats in the order of them in the chat list.  

Option | Description
-------|------------
`query` | Query to search for, if `query` is empty, returns up to 20 recently found chats.  
`limit` | Maximum number of chats to be returned.  

## Example

*  Search "pegel" in title or username of known chats, and limit the results to 17.

  ```lua
  searchChats("pegel", 17)
  ```
