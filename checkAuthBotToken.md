Check bot's authentication token to log in as a bot.  
Works only when authGetState returns authStateWaitPhoneNumber.  
Can be used instead of setAuthPhoneNumber and checkAuthCode to log in. Returns authStateOk on success.  
* `token` Bot token.  
