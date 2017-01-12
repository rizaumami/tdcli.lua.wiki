**Why I always get** `1484111513.000000 lua: attempt to call a nil value` **?**  
**The number always different and the functions are works.**  

You're missing a global callback function.  
Please create a global callback function on your script, even if it's just an empty one.  
Example, for a `getMessage` function and its `patternsByReply` custom callback:  
```lua
td.getMessage(msg.chat_id_, msg.reply_to_message_id_, patternsByReply, {
              chat_id = msg.chat_id_,
              text = msg.content_.text_
})
```
Create a blobal callback function:  
```lua
function patternsByReply(arg, data)
end
````

***
