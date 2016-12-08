Changes period of inactivity, after which the account of currently logged in user will be automatically deleted.  

```lua
changeAccountTtl(ttl)
```

Option | Description
-------|------------
`ttl` | New account TTL.

## Example

Destruct current account after 365 days of inactivity.

```lua
changeAccountTtl(365)
```
