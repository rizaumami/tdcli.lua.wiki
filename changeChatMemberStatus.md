Changes status of the chat member, need appropriate privileges.  
In channel chats, user will be added to chat members if he is yet not a member and there is less than 200 members in the channel.  
Status will not be changed until chat state will be synchronized with the server.  
Status will not be changed if application is killed before it can send request to the server.  
* `chat_id` Chat identifier.  
* `user_id` Identifier of the user to edit status, bots can be editors in the channel chats.  
* `status` New `status` of the member in the chat.  
status = Creator|Editor|Moderator|Member|Left|Kicked  
