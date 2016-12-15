Clears list of recently used stickers.

```lua
clearRecentStickers(is_attached)
```

Option | Description
-------|------------
`is_attached` | Pass `true` to clear list of stickers recently attached to photo or video files, pass `false` to clear the list of recently sent stickers

## Example

Clears list of recently sent stickers.

```lua
clearRecentStickers(0)
```