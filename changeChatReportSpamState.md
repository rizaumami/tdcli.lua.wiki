Reports chat as a spam chat or as not a spam chat.  

```lua
getChatReportSpamState(chat_id)
```

Can be used only if `ChatReportSpamState.can_report_spam` is `true`.  
After this request `ChatReportSpamState.can_report_spam` became `false` forever.  

Option | Description
-------|------------
`chat_id` | Chat identifier.  
`is_spam_chat` | If true, chat will be reported as a spam chat, otherwise it will be marked as not a spam chat.  

## Example

```lua
getChatReportSpamState(12345678)
```
