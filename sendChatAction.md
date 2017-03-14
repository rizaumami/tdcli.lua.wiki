Sends notification about user activity in a chat.  

```lua
sendChatAction(chat_id, action, progress)
```

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`action` | Action description. The actions are `Typing`, `Cancel`, `RecordVideo`, `UploadVideo`, `RecordVoice`, `UploadVoice`, `UploadPhoto`, `UploadDocument`, `GeoLocation`, `ChooseContact`, and `StartPlayGame`.  
`progress` | Upload progress in percents.

## Example

* ser typing message.

  ```lua
  sendChatAction(1234567890, 'Typing')
  ```

* User cancels typing.

  ```lua
  sendChatAction(1234567890, 'Cancel')
  ```

* User records a video.

  ```lua
  sendChatAction(1234567890, 'RecordVideo')
  ```

* User uploads a video.

  ```lua
  sendChatAction(1234567890, 'UploadVideo', 100)
  ```

* User records voice message.

  ```lua
  sendChatAction(1234567890, 'RecordVoice')
  ```

* User uploads voice message.

  ```lua
  sendChatAction(1234567890, 'UploadVoice', 100)
  ```

* User uploads a photo.

  ```lua
  sendChatAction(1234567890, 'UploadPhoto', 100)
  ```

* User uploads a document.

  ```lua
  sendChatAction(1234567890, 'UploadDocument', 100)
  ```

* User sends geolocation.

  ```lua
  sendChatAction(1234567890, 'GeoLocation')
  ```

* User chooses contact to send.

  ```lua
  sendChatAction(1234567890, 'ChooseContact')
  ```

* User starts to play a game.

  ```lua
  sendChatAction(1234567890, 'StartPlayGame')
  ```
