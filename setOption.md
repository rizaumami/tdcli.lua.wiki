Sets value of an option.  

```lua
setOption(name, option, value)
```

See list of available options on https://core.telegram.org/tdlib/options.  
Only writable options can be set.  

Option | Description
-------|------------
`name` | Name of the option.  
`option` | Represents value of an option; `Boolean`, `Empty`, `Integer`, and `String`.
`value` | New `value` of the option.  

## Example

```lua
setOption('network_unreachable', 'Boolean', 1)
```
