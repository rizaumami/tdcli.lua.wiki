Stops file downloading.  

```lua
cancelDownloadFile(file_id)
```

If file already downloaded do nothing.  

Option | Description
-------|------------
`file_id` | Identifier of file to cancel download.  

## Example

* Stop downloading file with id `212`.

  ```lua
  cancelDownloadFile(212)
  ```
