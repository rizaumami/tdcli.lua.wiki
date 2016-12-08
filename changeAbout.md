Changes about information of logged in user.  

```lua
changeAbout(about)
```

The about text will be shown on user link preview (https://telegram.me/username).

Option | Description
-------|------------
`about` | New value of `userFull.about`, 0-255 characters.  

## Example

Changes about information of logged in user to "_Whoami?_"

```lua
changeAbout('Whoami?')
```
