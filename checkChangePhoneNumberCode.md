Checks authentication code sent to change user's phone number.  

```lua
checkChangePhoneNumberCode(code)
```

Returns `authStateOk` on success.  

Option | Description
-------|------------
`code` | Verification `code` from SMS, voice call or flash call.  

## Example

```lua
checkChangePhoneNumberCode(8085)
```
