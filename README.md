# bloodslug

A slugify tool: turn titles into URL slugs. Written in [Blood](https://blood-lang.org/), the pre-alpha systems
language from Anomaly (the OpenCode team). Built on 2026-12-30 against
**Blood 0.0.28**. Blood is early pre-alpha with no backward compatibility,
so expect this code to need changes as the language moves.

## Usage

```
bloodslug [OPTIONS] [TEXT...]
  -s, --separator S   separator string (default "-")
      --max N         truncate slug to N characters (0 = no limit)
      --lower         lowercase output (default)
      --upper         uppercase output
      --help          this help
      --version       version
```

```sh
bloodslug "Café Ñandú über Straße!"   # cafe-nandu-uber-strasse
echo "Hello, World" | bloodslug      # hello-world
bloodslug -s _ --upper "Hello World" # HELLO_WORLD
```

Each argument is slugified separately (quote multi-word text); with no
arguments, stdin lines are slugified one per line. Runs of non-alphanumeric
characters collapse into one separator, with no leading/trailing separator.
`--max` truncates at a separator boundary when one is available instead of
cutting mid-word.

## Transliteration — honest scope

Accents are folded by a hand-written UTF-8 decoder covering Latin-1
Supplement and common Latin Extended-A: é→e, ñ→n, ü→u, ß→ss, æ→ae, œ→oe,
ł→l, š→s, and friends. This is **not** full Unicode transliteration:
Cyrillic, Greek, CJK, Arabic, emoji etc. are dropped (treated as
separators), not romanized.

## Build

```sh
# install Blood first: https://blood-lang.org/
blood test
blood build   # produces ./bloodslug (160 KB on Linux x86-64)
```

## License

MIT
