Manually adds new animation to the list of saved animations.  

```lua
addSavedAnimation(id)
```

New animation is added to the beginning of the list.  
If the animation is already in the list, at first it is removed from the list.  
Only video animations with MIME type "video/mp4" can be added to the list.  

Option | Description
-------|------------
`animation` | Animation file to add. Only known to server `animation`s (i. e. successfully sent via message) can be added to the list.  

## Example

```lua
addSavedAnimation(id)
```
