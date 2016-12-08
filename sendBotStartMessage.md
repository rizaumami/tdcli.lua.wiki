Invites bot to a chat (if it is not in the chat) and send `/start` to it.  

```lua
sendBotStartMessage(bot_user_id, chat_id, parameter)
```

Bot can't be invited to a private chat other than chat with the bot.  
Bots can't be invited to broadcast channel chats.  
Returns sent message.  
`UpdateChatTopMessage` will not be sent, so returned message should be used to update chat top message.  

Option | Description
-------|------------
`bot_user_id` | Identifier of the bot.  
`chat_id` | Identifier of the chat.  
`parameter` | Hidden `parameter` sent to bot for deep linking (https://api.telegram.org/bots#deep-linking). The parameters are `start` or `startgroup` or custom as defined by bot creator.

## Example

```lua
sendBotStartMessage(541771087, 1234567890, 'start')
```

```lua
sendBotStartMessage(541771087, 1234567890, 'startgroup')
```
