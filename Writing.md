Writes the contents of a list variable to a config file.

All previous contents of the file are overwritten.

If the file does not exist, a new one is created.

Comments can be added to entry nodes by having a special entry in the list whose key is prefixed with `#`.

Comments can be added to section nodes by having a special entry# in the list whose key is prefixed with `#>`.

Syntax:
```
(write|map) [script] config[uration] %~objects% (to|in[to]) [file] %string%
```

# Example Usage
```
function resetConfig():
    set {config::foo} to "hello"
    set {config::foo::bar} to "world"
    set {config::##foo} to "this is a comment for a key-value node"
    set {config::##>foo} to "this is a comment for a section node"
    write config {config::*} into "plugins/Skript/scripts/configs/config"
```

Produces the configuration:
```
foo: # this is a comment for a section node
    bar: "world"
foo: "hello" # this is a comment for a key-value node
```