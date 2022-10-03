LuaPrefix is a class which allows you to easily declare prefixes with seamless wildcard support.
By default, LuaPrefix uses a random number generator to create prefix strings.

## Globals

### `Prefix`
An empty prefix with NO targetname. Can be extended. Used for global-calling `Prefix:Unique()`.

## Methods

### Prefix:Unique() -> `Prefix`

Returns a randomly-generated prefix.

### Prefix:Wildcard() -> `Prefix`

Extends this prefix with a wildcard. Should not have `:Wildcard()` called on itself.

### Prefix:Extend(`Prefix` | `string`) -> `Prefix`

Extends this prefix with another prefix or a string. The passed argument is appended to current prefix and returned.