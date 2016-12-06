Changes user password.  
If new recovery email is specified, then error EMAIL_UNCONFIRMED is returned and password change will not be applied until email will be confirmed.  
Application should call getPasswordState from time to time to check if email is already confirmed.  
* `old_password` Old user password.  
* `new_password` New user password, may be empty to remove the password.  
* `new_hint` New password hint, can be empty. 
* `set_recovery_email` Pass True, if recovery email should be changed.  
* `new_recovery_email` New recovery email, may be empty.  
