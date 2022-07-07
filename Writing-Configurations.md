Writing a configuration file is similar to loading it... but the other way around! 
```
(write|map) [script] config[uration] %~objects% (to|in[to]) [file] %string%
```
The effect takes in a list variable and a string path to the configuration file. The list variable should be structured like the desired configuration.

To illustrate this process, consider the following list variable:
```
{config::blobs::bob::name} = "Bob the blob"
{config::blobs} = 200
{config::foo::bar} = "hello"
{config::foo::baz} = "world :)!"
{config::foo::foo} = "look ma! another foo!"
{config::lalala} = true
```
After running `write configuration {config::*} to "path/to/config.skconfig"`, the above list variable would get written to provided file like so:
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
> *The above example was shamelessly copy-pasted from the previous section*

By default, the only types supported by .skconfig are: `string`, `integer`, `number`, `boolean`. To extend the type set of .skconfig, users can register their custom value handlers.

**Note:** The variable to file mapping might not always be in the same order. This is because Skript's implementation of list variable sorts entries of a list specially, which can mess up reading the variable. The following code:
```
{thing::b} = 1
{thing::a} = 2
```
would produce:
```
a: 2
b: 1
```

## Node Comments
Writing also allows you to specify comments for nodes. This is done by simply adding a new entry in the list variable, prefixed with a special sequence. The prefix for simple key-value nodes is `#`, while for section nodes it's `#>`. **Note:** The comment symbol must be doubled to be escaped within a script.

For example, the list variable:
```
# Actual values
{config::foo} = 12
{config::giraffes::marie::age} = 100

# Comments
{config::#foo} = "The 'foo' value"
{config::#>giraffes} = "A list of giraffes"
{config::giraffes::marie::#age} = "Marie is quite an oldie :O"
```
would produce, when written:
```
foo: 12 # The 'foo' value
giraffes: # A list of giraffes
  marie:
    age: 100 # Marie is quite an oldie :O
```
**Note:** Comments cannot be read, only written. Although support for this is not hard to implement, we chose not to :)