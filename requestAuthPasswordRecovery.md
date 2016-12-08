Requests to send password recovery code to email.  

```lua
requestAuthPasswordRecovery()
```

Works only when `authGetState` returns `authStateWaitPassword`.  
Returns `authStateWaitPassword` on success.  

## Example

```lua
requestAuthPasswordRecovery()
```
