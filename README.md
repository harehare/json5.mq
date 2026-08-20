<h1 align="center">json5.mq</h1>

A [JSON5](https://spec.json5.org/) parser implemented as an [mq](https://github.com/harehare/mq) module.

## Features

- Single-line comments (`//`) and block comments (`/* */`)
- Single-quoted strings
- Unquoted identifiers as object keys
- Trailing commas in objects and arrays
- Hexadecimal numbers (`0xFF`)
- `Infinity`, `-Infinity`, `NaN`
- Unicode and hex escape sequences in strings (`\uXXXX`, `\xXX`)

## Installation

Copy `json5.mq` to your mq module directory, or place it anywhere and reference it with `-L`.

```sh
cp json5.mq ~/.local/mq/config/
```

### HTTP Import (no local installation needed)

If `mq` was built with the `http-import` feature, you can import directly from GitHub without any local setup. This requires the `--allow-http-import` flag, which is disabled by default:

```sh
mq --allow-http-import -I raw 'import "github.com/harehare/json5.mq" | json5::json5_parse(.) | ."host"' config.json5
```

Pin to a specific release with `@vX.Y.Z`:

```sh
mq --allow-http-import -I raw 'import "github.com/harehare/json5.mq@v1.0.0" | json5::json5_parse(.)' config.json5
```

## Usage

```sh
mq -L /path/to/modules -I raw \
  'import "json5" | json5::json5_parse(.)' input.json5
```

If you copied it to the mq built-in module directory:

```sh
mq -I raw 'import "json5" | json5::json5_parse(.)' input.json5
```

## API

### `json5_parse(input)`

Parses a JSON5 string and returns the corresponding mq value.

| Input type | Output |
|---|---|
| String | Parsed JSON5 value (object, array, string, number, bool, or `None`) |

Raises an error if the input is not valid JSON5.

## Example

Given `config.json5`:

```json5
{
  // Server configuration
  host: 'localhost',
  port: 8080,
  debug: true,
  tags: ['web', 'api',],  // trailing comma is fine
  limits: {
    maxRetries: 0xFF,     // hex number
    timeout: 30.5e3,
  },
}
```

```sh
mq -L . -I raw 'import "json5" | json5::json5_parse(.) | ."host"' config.json5
# => "localhost"

mq -L . -I raw 'import "json5" | json5::json5_parse(.) | ."limits"."maxRetries"' config.json5
# => 255
```

## Compatibility

Requires [mq](https://github.com/harehare/mq) v0.5 or later.

## License

MIT
