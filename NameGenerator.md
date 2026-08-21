# NameGenerator

A class for generating random names.

## Warning

NameGenerator extends UnInstantiable, so calling NameGenerator.new() will produce an error, see [[UnInstantiable]].

## Inherit

#### [[NameGenerator]] \< [[StringGenerator]] \< [[UnInstantiable]]

## Methods

### generate_name

```gdscript
static func generate_name(capitalize = true) -> String
```

Generates a pronounceable random name.

Examples:

- Bally
- Grid
- Sorry

If capitalize is true, the first letter is uppercase.

### generate_user_name

```gdscript
static func generate_user_name() -> String
```

Generates a random username.

The result may be:

- An unpronounceable string followed by three digits:
    - Mqhs028
    - Qatbhy899
- A pronounceable name followed by three digits:
    - Berry096
    - Com128
