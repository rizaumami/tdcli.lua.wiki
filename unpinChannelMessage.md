Removes pinned message in the supergroup channel.  

```lua
unpinChannelMessage(channel_id)
```

Needs editor privileges in the channel.  

Option | Description
-------|------------
`channel_id` | Identifier of the channel. 

## Example

* Unpin message on supergroup channel `1234567890`.

  ```lua
  unpinChannelMessage(1234567890)
  ```

  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```
