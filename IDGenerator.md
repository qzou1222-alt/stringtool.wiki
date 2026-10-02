# IDGenerator

A class for generating random IDs.

## Warning

IDGenerator extends UnInstantiable, so calling [[IDGenerator]].new() will produce an error.

## Inherit

#### [[IDGenerator]] \< [[StringGenerator]] \< [[UnInstantiable]]

## Methods

### generate_id

```gdscript
static func generate_id(length: int = 10) -> String
```

Generate an random ID.

> ⚠️Warning: calling `generate_id()` as many times may generate the same ID.

If you want to generate ordered id, use [generate_ordered_global_id()](#generate_ordered_global_id).

### generate_ordered_global_id

```gdscript
static func generate_ordered_global_id(length = null) -> String
```

Generate an ordered global ID, start at 0.

See [last_ordered_id](#last_ordered_id).

### to_nozero_id

```gdscript
static func to_nozero_id(id) -> String
```

Removes the ID's left zero and returns the new string.

### generate_global_id 

⚠️experimental

```gdscript
static func generate_global_id(length = 10, ignore_leading_zeros = true) -> String
```

Generate an ID and store up in [IDGenerator.global_ids](#global_ids).

You won't get the same id from this function in one running.

> ⚠️Experimental Warning: This function will block program when you called this function as many times,

because the more times it is called, the more times it needs to be iterated, and the program will completely stuck when you called it too more times.

See [global_ids](#global_ids).

## Variables

### global_ids

```gdscript
static var global_ids: Array[String] = []
```

The global IDs in this running. It will append when [generate_global_id()](#generate_global_id) called.

See [generate_global_id](#generate_global_id).

### last_ordered_id

```gdscript
static var last_ordered_id: int = -1
```

The last ordered ID in this running. It will add when [generate_ordered_global_id()](#generate_ordered_global_id).

See [generate_ordered_global_id](#generate_ordered_global_id).