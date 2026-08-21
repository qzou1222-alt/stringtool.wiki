# UnInstantiable

Base class for classes that cannot be instantiated which is similar to `@abstract`.

## Derived

### Directly Derived

- #### [[StringGenerator]]

- #### [[color]]

- #### [[color.Fore]]

- #### [[markdown]]

- #### [[MarkdownParser]]

- #### [[html]]

### Indirectly Derived

- #### [[IDGenerator]] \< [[StringGenerator]] \< [[UnInstantiable]]

- #### [[NameGenerator]] \< [[StringGenerator]] \< [[UnInstantiable]]

## Example

```gdscript
extends StringTool.UnInstantiable
class_name IAmExample
```
```gdscript
func _ready():
    IAmExample.new()
```
```
E x:xx:xx:xxx   string_tool.gd:15 @ _init(): This class cannot be instantiated
```
