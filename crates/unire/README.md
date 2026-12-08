# Unire

*A unified regex engine: one engine for many dialects.*

Unire is a pure-Rust regex engine with the features the `regex` crate leaves out: lookaround, back-references, atomic groups, and subroutine calls. It currently targets Oniguruma's syntax and matches as Oniguruma does, groups included, so TextMate grammars and Ruby patterns work as written.

- **Never hangs.** Backtracking is memoized and bounded, so a runaway pattern finishes or gives up instead of stalling.
- **Cheap to compile.** A pattern becomes a short program, with no automata built up front, so loading thousands of patterns costs little.
- **Fast on long text.** Searches skip ahead to where a match can start, and a pattern that has scanned enough text switches to automata from `regex-automata`.

```toml
[dependencies]
unire = "0.1.0"
```

```rust
use unire::Regex;

let regex = Regex::new(r"(?<!\w)(?<name>\w+)(?=\()").unwrap();
let captures = regex.captures("x = call(1)").unwrap().unwrap();
assert_eq!(captures.name("name").unwrap().as_str(), "call");
```

## Status

Early. Supported:

- Oniguruma's syntax: line anchors, `\A`, `\z`, `\Z`, `\G`, Unicode POSIX classes and properties, `(?imx)` flags, lookahead and lookbehind (unbounded too), atomic groups, possessive quantifiers, back-references, named groups, subroutine calls (`\g<name>`, recursive too), conditional groups (`(?(cond)yes|no)`), the absent repeater (`(?~absent)`), `\K`, `\R`, and `\X`.
- Case folding to several characters, both ways: `ß` matches `ss` and `ss` matches `ß`.
- Searching from a position, with `\G` anchored there, allocating nothing once warm.
- `RegexSet`: several patterns searched as one, returning the leftmost match, ties going to the first pattern, as a TextMate tokenizer needs.

## Future work

- Remaining Oniguruma constructs: absent expressions (`(?~|...|...)`), lookaround conditions in conditionals, text segment boundaries (`\y`, `\Y`), and back-references to a recursion level (`\k<name+1>`).
- Additional syntax dialects: PCRE (including PCRE flag defaults, `(?R)`/`(?&name)` recursion, branch reset groups, and backtracking control verbs), ECMAScript, Python, and Rust `regex`.

## Minimum Rust version

Rust 1.85 or newer. Raising it is a minor-version change, noted in the changelog.

## License

MIT or Apache-2.0.
