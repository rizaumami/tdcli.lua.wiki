Returns list of installed sticker sets.  

```lua
getStickerSets(only_enabled)
```

Option | Description
-------|------------
`only_enabled` | If `true`, returns only enabled sticker sets.  

## Example

* Get installed sticker sets, but returns only the enabled sticker sets.

  ```lua
  getStickerSets(1)
  ```

* Returns all of installed sticker sets.

  ```lua
  getStickerSets(0)
  ```
