Deletes users from contacts list.  

```lua
deleteContacts(user_ids)
```

Option | Description
-------|------------
`user_ids` | Identifiers of users to be deleted.  

## Example

```lua
deleteContacts({[0] = 133780085})
```

```lua
deleteContacts({[0] = 133780085, 11111111, 98765432})
```
