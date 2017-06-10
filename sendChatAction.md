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
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User cancels typing.

  ```lua
  sendChatAction(1234567890, 'Cancel')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User records a video.

  ```lua
  sendChatAction(1234567890, 'RecordVideo')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User uploads a video.

  ```lua
  sendChatAction(1234567890, 'UploadVideo', 100)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User records voice message.

  ```lua
  sendChatAction(1234567890, 'RecordVoice')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User uploads voice message.

  ```lua
  sendChatAction(1234567890, 'UploadVoice', 100)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User uploads a photo.

  ```lua
  sendChatAction(1234567890, 'UploadPhoto', 100)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User uploads a document.

  ```lua
  sendChatAction(1234567890, 'UploadDocument', 100)
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User sends geolocation.

  ```lua
  sendChatAction(1234567890, 'GeoLocation')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User chooses contact to send.

  ```lua
  sendChatAction(1234567890, 'ChooseContact')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```

* User starts to play a game.

  ```lua
  sendChatAction(1234567890, 'StartPlayGame')
  ```
  **Response**:
  ```js
  {
    ID = "Ok"
  }
  ```
