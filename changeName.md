Changes first and last names of logged in user.  

```lua
changeName(first_name, last_name)
```

If something changes, updateUser will be sent.  

Option | Description
-------|------------
`first_name` | New value of user first name, 1-255 characters.  
`last_name` | New value of optional user last name, 0-255 characters.  

## Example

Change currently logged in users first name to "Maman" and last name to "Suparman".

```lua
changeName('Maman', 'Suparman')
```
