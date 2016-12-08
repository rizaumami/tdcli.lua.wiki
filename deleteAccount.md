Deletes the account of currently logged in user, deleting from the server all information associated with it.  

```lua
deleteAccount(reason)
```

Account's phone number can be used to create new account, but only once in two weeks.  
  

Option | Description
-------|------------
`reason` | Optional `reason` of account deletion.

## Example

```lua
deleteAccount('I have no reasons')
```
