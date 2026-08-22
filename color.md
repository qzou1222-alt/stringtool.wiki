# color

A class for converting color strings.

## Inherit

#### [[color]] \< [[UnInstantiable]]

## Methods

### hex_to_rgb

```gdscript
static func hex_to_rgb(hex) -> Array[int]
```

Converts a color string to RGB (Red, Green, Blue). The hex parameter should be a valid HTML-style hexadecimal color string.

See [rgb_to_hex()](#rgb_to_hex).

### rgb_to_hex

```gdscript
static func rgb_to_hex(rgb, hashtag = true, capitalize_hex = true) -> String
```

Converts RGB values to a color string. If hashtag is true, a "#" will be added in front of it.

If capitalize_hex is true, the letters will be converted to uppercase.

See [hex_to_rgb()](#hex_to_rgb).

## Nested Classes

- ### [[color.Fore]]