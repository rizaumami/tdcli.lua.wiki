Bots only.  
Informs server about number of pending bot updates if they aren't processed for a long time.  

```lua
setBotUpdatesStatus(pending_update_count, error_message)
``` 

Option | Description
-------|------------
`pending_update_count` | Number of pending updates.  
`error_message` | Last error's message. 

## Example

```lua
setBotUpdatesStatus(pending_update_count, error_message)
```
