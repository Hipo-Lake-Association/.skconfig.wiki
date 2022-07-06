Welcome to the .skconfig wiki!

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