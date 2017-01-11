**Why I always get** `1484111513.000000 lua: attempt to call a nil value` **?**  
**The number always different an the functions are works.**  
You're missing a callback function.  
Please create a callback function on your script, even if it's just an empty one.  
The callback name must follow this format: function name + `_cb`  
Example: `sendText_cb` is callback for `sendtext` function.