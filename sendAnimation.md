Send an animation message

```lua
sendAnimation(chat_id, reply_to_message_id, disable_notification, from_background, reply_markup, animation, width, height, caption)  
```

Option | Description
-------|------------
`animation` | Animation file to send
`thumb` | Animation thumb, if available
`width` | Width of the animation, may be replaced by the server
`height` | Height of the animation, may be replaced by the server 
`caption` | Animation caption, 0-200 characters

## Example

* Send animation message from a message with `id` 212.

  ```lua
  sendAnimation(1234567890, 0, 0, 1, nil, 212, nil, nil, 'This is a caption')  
  ```

* Send animation message by its `persistent_id`.

  ```lua
  sendAnimation(1234567890, 0, 0, 1, nil, 'BQADBQADqQkAAmWZcgOrnrb11_LuQwI')  
  ```
