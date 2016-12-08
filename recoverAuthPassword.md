Recovers password with recovery code sent to email.  

```lua
recoverAuthPassword(recovery_code)
```

Works only when authGetState returns authStateWaitPassword.  
Returns authStateOk on success.  

Option | Description
-------|------------
`recovery_code` | Recovery code to check.  

## Example

```lua
recoverAuthPassword(6666)
```
