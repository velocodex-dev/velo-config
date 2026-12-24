# config

Configuration loader for Velocodex: `.env`, simple TOML, typed getters, and merges.

## Installation

```sh
velocodex add config
```

or:

```toml
[dependencies]
config = "github:ZFOURTYONE2716/velo-config"
```

## Usage

```velo
import "pkg:config" as config

let env = config.load_dotenv(".env")
let file = config.load_toml("app.toml")
let cfg = config.merge(env, file)

let host = config.get(cfg, "db.host", "localhost")
let port = config.get_int(cfg, "db.port", 5432)
let debug = config.get_bool(cfg, "debug", false)
let ratio = config.get_float(cfg, "ratio", 1.5)
```

## API

| Function | Description |
|---|---|
| `new() -> Config` | Empty config |
| `set(cfg, key, value)` | Set/overwrite a value |
| `get(cfg, key, def) -> Str` | Read string with fallback |
| `get_int(cfg, key, def) -> Int` | Read integer with fallback |
| `get_float(cfg, key, def) -> Float` | Read float with fallback |
| `get_bool(cfg, key, def) -> Bool` | Read bool (`true/false`, `1/0`, `yes/no`, `on/off`) |
| `has(cfg, key) -> Bool` | Check key presence |
| `keys(cfg) -> [Str]` | List keys |
| `size(cfg) -> Int` | Number of keys |
| `merge(base, over) -> Config` | Merge with `over` winning |
| `parse_dotenv(text) -> Config` | Parse `.env` text |
| `parse_toml(text) -> Config` | Parse simple TOML text |
| `load_dotenv(path) -> Config` | Read `.env` file |
| `load_toml(path) -> Config` | Read TOML file |
| `require(cfg, key) -> Str` | Return value or panic when missing |

## Format support

- `.env`: comments, `export` prefix, single/double quoted values, inline comments outside quotes.
- TOML subset: sections `[section]`, `key = value`, quoted strings, numbers, booleans; nested keys flattened as `section.key`.