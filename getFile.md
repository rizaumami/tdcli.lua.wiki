Returns information about a file, offline request.  

```lua
getFile(file_id)
```  

Option | Description
-------|------------
`file_id` | Identifier of the file to get (eg. `msg.content_.photo_.sizes_[0].photo_.id_`).

## Example

* Returns information about file with id `9`.

  ```lua
  getFile(9)
  ```
  **Response**:
  ```js
  {
    ID = "File",
    id_ = 9,
    path_ = "/home/anu/tdcli.lua/.telegram-cli/data/photo/6188127393781229523.jpg",
    persistent_id_ = "AgADBQAD06cxGxSl4FUbfqkUwe1qFGNQyjIABKHMsF7YDwEFE4sDAAEC",
    size_ = 2651
  }
  ```