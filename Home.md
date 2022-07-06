Welcome to the .skconfig wiki! This is a basic system to facilitate access to Skript's simplistic configuration format.

# Reading
Maps the contents of a config to a list variable. This fails for inexistent files or files that violate the format.

Syntax:
```
load [script] config[uration] %string% in[to] %~objects%
```

## Example Usage
Config File
```
foo:
    bar: "world"
foo: "hello"
```
Skript File
```
on load:
    load config "plugins/Skript/scripts/configs/config" into {config::*}
```
This is how your variables will look like
```
{config::foo} = "hello"
{config::foo::bar} = "world"
```

## Parsers
By default, skconfig only supports string, integer, double and boolean types. If you want to add support for other types you will have to register your own parser.

### Example Item Type Parser
```
function parseItem(input: object, parse: boolean) :: object:
    if {_parse} is true: # it means the input should undergo parsing
        return {_object} parsed as item
    else: # serialise (convert to config string)
        return "%{_object}%"

on load:
    register config "item" handler with function "parseItem"
```
By using this, you can now use item types like `stone`, `diamond helmet` in your config now.