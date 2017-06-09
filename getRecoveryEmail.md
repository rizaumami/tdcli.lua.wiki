Returns set up recovery email.   

```lua
getRecoveryEmail(password)
```

Option | Description
-------|------------
`password` | Current user `password`  

## Example

```lua
getRecoveryEmail('my53cr37p455w0rd')
```
**Response**:
```js
{
  ID = "RecoveryEmail",
  recovery_email_ = "imel@anu.org"
}
```