Searches for messages with given words in the chat.  

```lua
searchChatMessages(chat_id, query, from_message_id, limit, filter)
```

Returns result in reverse chronological order, i. e. in order of decreasimg message_id.  
Doesn't work in secret chats.  

Option | Description
-------|------------
`chat_id` | Chat identifier to search in.  
`query` | Query to search for 
`from_message_id` | Identifier of the message from which we need a history, you can use 0 to get results from beginning.  
`limit` | Maximum number of messages to be returned, can't be greater than 100.  
`filter` | Filter for content of searched messages.  

filter = Empty|Animation|Audio|Document|Photo|Video|Voice|PhotoAndVideo|Url|ChatPhoto  

## Example

```lua
searchChatMessages(12345678, 'merbot', 0, 17, '')
```
