Loading a configuration file is pretty straightforward, using the following effect:
```
load [script] config[uration] %string% in[to] %~objects%
```
The effect takes in a string path to the configuration file and a list variable in which to store entries, indexed by their path to the configuration's root.

To illustrate this process, consider the following configuration:
```
blobs:
  bob: 
    name: "Bob the blob"
blobs: 200
foo:
  bar: "hello"
  baz: "world :)!"
  foo: "look ma! another foo!"
lalala: true
```
After running `load configuration "path/to/config.skconfig" into {config::*}`, the above configuration would get mapped to the following list variable structure:
```
{config::blobs::bob::name} = "Bob the blob"
{config::blobs} = 200
{config::foo::bar} = "hello"
{config::foo::baz} = "world :)!"
{config::foo::foo} = "look ma! another foo!"
{config::lalala} = true
```
By default, the only types supported by .skconfig are: `string`, `integer`, `number`, `boolean`. To extend the type set of .skconfig, users can register their custom value handlers.