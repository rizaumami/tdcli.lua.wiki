Returns information about a file by its persistent id, offline request.  

```lua
getFilePersistent(persistent_file_id)
```

Option | Description
-------|------------
`persistent_file_id` | Persistent identifier of the file to get.  

## Example

* Get information for file `AgADBAADyNM3Gw4dZAc3cMcrPSZ5g4J6XhkABP2pQwPTpi3dnG0EAAEC`.

  ```lua
  getFilePersistent('AgADBAADyNM3Gw4dZAc3cMcrPSZ5g4J6XhkABP2pQwPTpi3dnG0EAAEC')
  ```
  **Response**:
  ```js
  {
    ID = "File",
    id_ = 1160,
    path_ = false,
    persistent_id_ = "AgADBAADyNM3Gw4dZAc3cMcrPSZ5g4J6XhkABP2pQwPTpi3dnG0EAAEC",
    size_ = 9668
  }
  ```