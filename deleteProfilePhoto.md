Deletes profile photo.  

```lua
deleteProfilePhoto(profile_photo_id)
```

If something changes, updateUser will be sent.  

Option | Description
-------|------------
`profile_photo_id` | Identifier of profile photo to delete.  

## Example

* Deletes currently logged in profile photo. A user can have alots of profile photo, this example remove profile photo wich its id is `45`.

  ```lua
  deleteProfilePhoto(45)
  ```
