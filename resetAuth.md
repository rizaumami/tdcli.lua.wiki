Logs out user.  

```lua
resetAuth()
resetAuth(force)
```

If `force` == `false`, begins to perform soft log out, returns `authStateLoggingOut` after completion.  
If `force` == `true` then succeeds almost immediately without cleaning anything at the server, but returns error with code `401` and description "Unauthorized".  

Option | Description
--------|-----------------
`force`| If `true`, just delete all local data. Session will remain in list of active sessions.  

## Example  
* Soft log out from currently logged in user.  
```lua
resetAuth()
resetAuth(false)
```
* Log out from currently logged in user and delete all of its local data.
```lua
resetAuth(true)
```