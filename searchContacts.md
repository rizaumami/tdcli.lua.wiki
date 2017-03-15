Searches for specified query in the first name, last name and username of the known user contacts.  

```lua
searchContacts(query, limit)
```

Option | Description
-------|------------
`query` | Query to search for, can be empty to return all contacts.  
`limit` | Maximum number of users to be returned.  

## Example

* Search for "Mimin" in known user contacts. Limit the results to 5.

  ```lua
  searchContacts('Mimin', 5)
  ```
