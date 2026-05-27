# Architecture

This page documents the design decisions ezicode makes and the reasoning behind them. If you're trying to figure out whether ezicode is the right fit for your project, this is the page to read first.

## The boundary: UCD inside, CLDR outside

Unicode the *standard* is two parts.

The **Unicode Character Database (UCD)** is the character model: properties, decompositions, casing, scripts, line break classes, combining classes, named sequences. It's bounded, version-pinned (one release per year), and small enough to bake into a binary as static tables. The data is the same for every locale on Earth.

The **Common Locale Data Repository (CLDR)** is the locale model: dates, numbers, currencies, plurals, calendars, units, sort orders for individual languages, transliteration rules, message formatting. It is unbounded and grows every release. Per-locale data runs to hundreds of megabytes total. CLDR is fundamentally different from UCD: there isn't a single answer, there are hundreds of locale-specific answers, and you need a data-loading story to deal with that.

ezicode is a **UCD library**, full stop. CLDR is not a thing we attempt. If you need locale formatting, the right pattern is to write a thin wrapper around ICU4X or ICU4C in a separate module that depends on ezicode for the character layer. This mirrors ICU4X's own design, where `icu_normalizer` and `icu_properties` are separate crates from `icu_calendar` and `icu_datetime`.

The reason for the boundary, plainly: trying to bundle CLDR into a small Zig library would either make it not small or make the CLDR support sparse and wrong. Better to do one job well and leave the other to a library built for it.

## Comptime-const tables

Every property table in ezicode is generated at build time by a small Zig program reading the UCD source files, and the output is a `const` Zig source file imported by the library. Lookups walk a page table that lives in `.rodata`.

The consequence:

- No runtime initialization. The first call to a property function is the same speed as the millionth.
- No allocator parameter on property functions. They can't fail.
- Thread-safe by construction. There's nothing to synchronize because there's no mutable state.
- Dead code elimination works. If you don't use the script tables, the linker drops them.
- Larger binary. Worst case, with everything pulled in: a few hundred KB of table data. In practice, much less because the linker removes unused tables.
- Longer build for the codegen step. Generators run once per `zig build` in clean builds, cached afterwards.

The alternative — bundling a binary blob and parsing it at startup — saves binary size when the data file would be reused across multiple consumers, but it adds an init path, an allocator, and a thread-safety problem. For a library expected to be embedded in single binaries that link statically, the comptime-const approach is the better tradeoff.

## Page tables, not direct arrays

A direct lookup table indexed by codepoint would need 1,114,112 entries, one per scalar. For an enum with a couple bytes per entry, that's a few megabytes. Most of those entries are the same value (Common, or unassigned). Page tables collapse repeated pages into a single canonical copy, indexed through a smaller top-level table. The result is typically 30–80 KB per property instead of 1+ MB, with one extra indirection on lookup.

ASCII path is single-indirection because the first page is hot and inlines well. Lookups in the rest of the BMP and supplementary planes are two indirections.

## Allocation discipline

ezicode functions divide cleanly into two categories.

**Allocator-free**: properties, scripts, single-codepoint case mapping queries, width, simple case folding queries, encoding length queries. Anything that produces bounded output sized by the input. These don't take an allocator parameter and can't fail.

**Allocator-taking**: batch normalization, full case folding of a string, anything that produces unbounded output. These take an explicit `std.mem.Allocator` and return `error{OutOfMemory}!T`.

There's a third category: streaming normalization and segmentation iterators. These produce unbounded output over many calls but use a fixed internal buffer the caller provides or the type owns. They don't allocate. See [[Normalization](https://claude.ai/chat/Normalization)](Normalization) for the streaming Normalizer specifically.

The rule for callers: if a function takes an allocator, it can allocate. If it doesn't, it can't. No hidden mallocs, no surprise GCs, no thread-local pools. This makes ezicode usable in places where ICU and most other Unicode libraries aren't, including embedded contexts.

## Comptime tables and Zig's strengths

This whole design takes advantage of properties Zig has that most languages don't:

- `comptime` data can be const-folded into immediate operands. Constants compile to literals, not table lookups, where possible.
- `const` data goes in `.rodata` automatically. The linker drops unreferenced sections.
- `inline for` over a comptime slice generates specialized branches at compile time.
- Allocator-as-parameter is a real protocol the language ecosystem follows. There's no global allocator to fight.

A Rust port of this design is possible but would require explicit `OnceLock` machinery and more macro plumbing. A Go port wouldn't work cleanly because there's no comptime; everything would be runtime init. The choice of Zig isn't incidental; it's load-bearing for what ezicode is.

## What's not in the library, and why

Some deliberate omissions, with reasons:

**Character names.** Looking up the name of a codepoint ("LATIN CAPITAL LETTER A") requires the largest single table in the UCD, on the order of 400–500 KB compressed via word-tokenization. The data has no use in any algorithm; it's only useful for displaying names to humans, which is a niche application. ezicode skips it to keep the binary footprint focused. If you need names, a small companion library could be built; the data is ready in `UnicodeData.txt`.

**Bidi today.** UAX #9 (Bidirectional Algorithm) is in scope and on the roadmap. It's closed and gradable like the line breaker, just non-trivial in size. Not in 0.x yet.

**Collation today.** UTS #10 (Unicode Collation Algorithm) root DUCET is in scope. Tailored locale collation is CLDR and out of scope. Not in 0.x yet.

**Regex.** Zig doesn't have a comptime regex library yet. ezicode's property tables would be a natural foundation if someone wanted to build one. Outside scope for ezicode itself.

## Test corpus driven

Every algorithm with an official UCD conformance test file has every row of that file checked on every test build. NormalizationTest.txt, GraphemeBreakTest.txt, WordBreakTest.txt, SentenceBreakTest.txt, LineBreakTest.txt. Plus every-codepoint walks for properties, derived properties, script assignments, and quick-check results. Plus hostile inputs the standard doesn't include (Zalgo combining-mark stress, malformed UTF-8, Stream-Safe boundary cases).

This is the most important architectural choice in the project and the one that takes the longest to do well. See [[Testing](https://claude.ai/chat/Testing)](Testing) for the full picture.

## Module layout

```
src/
  encoding/        UTF-8, UTF-16, UTF-32, transcoding
  unicode/
    properties/    general category, derived core, numeric, etc.
    casing/        simple, full, locale
    scripts/       Script and Script_Extensions
    segmentation/  graphemes, words, sentences, lines
    normalization/ NFC/NFD/NFKC/NFKD batch + streaming
    width/         East Asian Width + combining marks
  utils/           shared helpers
```

Each submodule under `unicode/` is independently importable. If you only use grapheme segmentation, you don't pay for normalization tables in your binary.