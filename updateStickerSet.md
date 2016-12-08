Installs/uninstalls or enables/archives sticker set.  

```lua
updateStickerSet(set_id, is_installed, is_enabled)
```

Official sticker set can't be uninstalled, but it can be archived.  

Option | Description
-------|------------
`set_id` | Identifier of the sticker set.  
`is_installed` | New value of `is_installed`  
`is_enabled` | New value of `is_enabled`  

## Example

```lua
updateStickerSet(set_id, is_installed, is_enabled)
```
