Resends authentication code to the user.  

```lua
resendAuthCode()
```

Works only when `authGetState` returns `authStateWaitCode` and `next_code_type` of result is not null.  
Returns `authStateWaitCode` on success.  

## Example

```lua
resendAuthCode()
```
