Changes chat photo.  
Photo can't be changed for private chats.  
Photo will not change until change will be synchronized with the server.  
Photo will not be changed if application is killed before it can send request to the server.  
There will be update about change of the photo on success. Otherwise error will be returned.  
* `chat_id` Chat identifier.  
* `photo` New chat `photo`. You can use zero InputFileId to delete `photo`. Files accessible only by HTTP URL are not acceptable.  
