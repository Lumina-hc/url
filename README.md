# url

Percent-encoding and query-string helpers for [LuminaLang](https://github.com/Lumina-hc/LuminaLang).

## Install

```bash
pho add url
```

## Usage

```lum
use io::println
use url::escape, parse_query, build_query

fn main() i32 {
    println(escape("a b/c"))
    let q: map = parse_query("?q=hello+world&lang=zh&page=2")
    println(q["q"])
    println(build_query(q))
    back 0
}
```

```
a%20b%2Fc
hello world
lang=zh&page=2&q=hello%20world
```

## API

| Function | Result |
| -------- | ------ |
| `escape(s) string` | RFC 3986 percent-encoding: leaves `A-Z a-z 0-9 - . _ ~`, encodes every other UTF-8 byte as `%XX` (uppercase); space becomes `%20` |
| `unescape(s) string` | decodes `%XX` (upper or lower case); invalid or truncated escapes are kept literally; `+` is not changed; raw UTF-8 text passes through |
| `unescape_query(s) string` | like `unescape`, but `+` becomes a space |
| `parse_query(q) map` | parses `a=1&b=2`; strips a leading `?` and stops at `#`; keys and values are decoded with `unescape_query`; a pair without `=` has value `""`; empty keys and empty pairs are skipped; a repeated key keeps the last value |
| `build_query(m) string` | builds `k=v&...` with keys sorted ascending and both sides `escape`d; deterministic output |
| `raw_query(u) string` | the substring between `?` and `#` (or end) of a URL, without decoding; `""` if there is no `?` |

## License

Apache-2.0
