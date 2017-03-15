Asynchronously downloads file from cloud.  

```lua
downloadFile(file_id)
```

Updates `updateFileProgress` will notify about download progress.  
Update `updateFile` will notify about successful download.  

Option | Description
-------|------------
`file_id` | Identifier of file to download.  

## Example

* Download file with id `17`

  ```lua
  downloadFile(17)
  ```
