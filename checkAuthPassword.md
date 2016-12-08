Checks password for correctness.  

```lua
checkAuthPassword(password)
```

Works only when `authGetState` returns `authStateWaitPassword`.  
Returns `authStateOk` on success.  

Option | Description
-------|------------
`password` | Password to check.  

## Example

```lua
checkAuthPassword('mysecretp4ssw0rd')
```
