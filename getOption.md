Returns value of an option by its name.  

```lua
getOption(name)
```

See list of available options on https://core.telegram.org/tdlib/options.  

Option | Description
-------|------------
`name` | Name of the option.  

## Example

```lua
getOption('network_unreachable')
```

**Response**:

```js
{
  ID = "OptionBoolean",
  value_ = false
}
```
