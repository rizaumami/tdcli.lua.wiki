Changes username of logged in user.  

```lua
changeUsername(username)
```

If something changes, `updateUser` will be sent.  
 
Option | Description
-------|------------
`username` | New value of `username`. Use empty string to remove `username`. 

## Example

* Change currently logged in username to "wiro212"

  ```lua
  changeUsername('wiro212')
  ```

* Delete currently logged in username.

  ```lua
  changeUsername('')
  ```
