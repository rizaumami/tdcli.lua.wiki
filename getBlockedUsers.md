Returns users blocked by the current user.  

```lua
getBlockedUsers(offset, limit)
```  

Option | Description
-------|------------
`offset` | Number of users to skip in result, must be non-negative.  
`limit` | Maximum number of users to return, can't be greater than 100.

## Example

* Get 20 blocked users

  ```lua
  getBlockedUsers(0, 20)
  ```
