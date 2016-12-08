Returns profile photos of the user.  

```lua
getUserProfilePhotos(user_id, offset, limit)
```

Result of this query can't be invalidated, so it must be used with care.  

Option | Description
-------|------------
`user_id` | User identifier.  
`offset` | Photos to skip, must be non-negative.  
`limit` | Maximum number of photos to be returned, can't be greater than 100.  

## Example

```lua
getUserProfilePhotos(133780085, 0, 17)
```
