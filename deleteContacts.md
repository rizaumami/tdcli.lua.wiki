Deletes users from contacts list.  

```lua
deleteContacts(user_ids)
```

Option | Description
-------|------------
`user_ids` | Identifiers of users to be deleted.  

## Example

* Deletes `133780085` from contacts list. 

  ```lua
  deleteContacts({[0] = 133780085})
  ```

* Deletes `133780085`, `11111111`, and `98765432` from contacts list. 

  ```lua
  deleteContacts({[0] = 133780085, 11111111, 98765432})
  ```
