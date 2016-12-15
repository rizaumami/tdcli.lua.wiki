Returns list of archived sticker sets.

```lua
getArchivedStickerSets(is_masks, offset_sticker_set_id, limit)
```

Option | Description
-------|------------
`is_masks` | Pass `true` to return masks, pass `false` to return stickers 
`offset_sticker_set_id` | Identifier of the sticker set from which return the result 
`limit` | Maximum number of sticker sets to return

## Example

```lua
getArchivedStickerSets(0, 0, 17)
```