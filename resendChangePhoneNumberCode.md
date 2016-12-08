Resends authentication code sent to change user's phone number.  

```lua
resendChangePhoneNumberCode()
```

Works only if in previously received `authStateWaitCode` `next_code_type` was not null.  
Returns `authStateWaitCode` on success.  

## Example

```lua
resendChangePhoneNumberCode()
```
