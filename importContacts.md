Adds new contacts/edits existing contacts, contacts user identifiers are ignored.  

```lua
importContacts(phone_number, first_name, last_name, user_id)
```

Returns list of corresponding users in the same order as input contacts.  
If contact doesn't registered in Telegram, user with id == 0 will be returned.  

Option | Description
-------|------------
`contacts` | List of `contacts` to import/edit.  

## Example

```lua
importContacts(621234567890, 'Si', 'Anu', 133780085)
```
