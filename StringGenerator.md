# StringGenerator

A class for generated random strings.

## Warning
StringGenerator extends UnInstantiable, so calling StringGenerator.new() will produce an error, see [[UnInstantiable]].

## Inherit

#### [[StringGenerator]] \< [[UnInstantiable]]

## Derived

### Directly Derived

- #### [[NameGenerator]]
- #### [[IDGenerator]]

## Methods

### is_valid_format

```gdscript
static func is_valid_format(string) -> bool
```
Check a string is a valid format.

Not allow letters expect L, l, n, s, c, a.

### specific

```gdscript
static func specific(length, chars = LETTERS + NUMBERS) -> Variant
```
Select characters from the given characters to generate a string.

Returns null if chars is empty.

LETTERS and NUMBERS, see [StringTool.LETTERS](Home#LETTERS) and [StringTool.NUMBERS](Home#NUMBERS).

### from_format 

> ⚠️experimental

```gdscript
static func from_format(format) -> String
```

Generates a string in the given format.

- L: Uppercase letter
- l: Lowercase letter
- n: Numeric digit (0-9)
- s: Symbol character
- c: Chinese character (0x4E00 ~ 0x9FFF)
- a: Any Unicode character in 0x0000 ~ 0xFFFF ⚠️

Format strings may only use the special letters L, l, n, s, c, and a.

Any other alphabetic character is considered invalid.

See [**is_valid_format()**](#is_valid_format).

Experimental Warning: format character "a" is experimental because it will pick from most characters in Unicode.

This includes Chinese characters, uncommon symbols, and even control characters.

## Example

```gdscript
print(StringTool.StringGenerator.specific(10))
print(StringTool.StringGenerator.from_format("Llllnnn"))
```
Maybe output:
```
uS1g7Msa9h
Mehs028
```