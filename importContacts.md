Adds new contacts/edits existing contacts, contacts user identifiers are ignored.  

```lua
importContacts(phone_number, first_name, last_name, user_id)
```

Returns list of corresponding users in the same order as input contacts.  
If contact doesn't registered in Telegram, user with id == 0 will be returned.  
`phone_number` is prefixed with country code without plus (`+`) sign.

Option | Description
-------|------------
`contacts` | List of `contacts` to import/edit.  

## Example

* Add "Si Anu" to contacts. The phone number is prefixed with country code wtihout plus sign, in this example `+62` is the country code for Indonesia.

  ```lua
  importContacts(62123456789090, 'Si', 'Anu', 133780085)
  ```
