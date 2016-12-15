Returns list of recently used stickers

```lua
getRecentStickers(is_attached)
```
Option | Description
-------|------------
`is_attached` | Pass `true` to return stickers and masks recently attached to photo or video files, pass `false` to return recently sent stickers

## Example

Returns list of recently sent stickers.

```lua
getRecentStickers(0)
```