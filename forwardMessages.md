Forwards previously sent messages.  
Returns forwarded messages in the same order as message identifiers passed in message_ids.  
If message can't be forwarded, null will be returned instead of the message.  
UpdateChatTopMessage will not be sent, so returned messages should be used to update chat top message.  
* `chat_id` Identifier of a chat to forward messages.  
* `from_chat_id` Identifier of a chat to forward from.  
* `message_ids` Identifiers of messages to forward.  
* `disable_notification` Pass true, to disable notification about the message.  
* `from_background` Pass true, if the message is sent from background.  
