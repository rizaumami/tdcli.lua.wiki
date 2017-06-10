Returns current chat report spam state.  

```lua
getChatReportSpamState(chat_id)
``` 

Option | Description
-------|------------
`chat_id` | Chat identifier. 

## Example

```lua
getChatReportSpamState(1234567890)
```

**Response**:
```js
{
  ID = "ChatReportSpamState",
  can_report_spam_ = false
}
```
