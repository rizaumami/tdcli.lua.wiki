Creates new channel supergroup chat from existing group chat and send corresponding messageChatMigrateTo and messageChatMigrateFrom. Deactivates group.  

```lua
migrateGroupChatToChannelChat(chat_id)
```

Option | Description
-------|------------
`chat_id` | Group chat identifier.  

## Example

```lua
migrateGroupChatToChannelChat(1234567890)
```
