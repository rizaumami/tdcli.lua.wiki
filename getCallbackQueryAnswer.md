Sends callback query to a bot and returns answer to it.  
Unavailable for bots.  

```lua
getCallbackQueryAnswer(chat_id, message_id, text, show_alert, url)
``` 

Option | Description
-------|------------
`chat_id` | Identifier of the chat with a message.  
`message_id` | Identifier of the message, from which the query is originated.  
`payload` | Query `payload`. 

## Example

```lua
getCallbackQueryAnswer(chat_id, message_id, text, show_alert, url)
```
