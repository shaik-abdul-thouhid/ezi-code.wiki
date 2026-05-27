# Segmentation

ezicode implements all four text segmentation algorithms defined in UAX #29 and UAX #14: grapheme clusters, words, sentences, and line breaks. All four are iterator-shaped and zero-allocation.

## Why segmentation matters

A codepoint is not a character. A user-perceived character may be made of multiple codepoints: a letter plus combining marks, an emoji with skin-tone and gender modifiers, a flag built from two regional indicator letters. Counting codepoints, slicing by codepoint, or moving the cursor by codepoint will produce visible bugs on any non-ASCII text.

Grapheme cluster segmentation is the right primitive for "where can I cut this string without breaking a character?" Word segmentation is the right primitive for "where do I underline on double-click?" Sentence segmentation is for prose analysis. Line segmentation is for soft-wrapping text to fit a column.

## Grapheme clusters (UAX #29)

```zig
const ezicode = @import("ezicode");
const seg = ezicode.unicode.segmentation;

const text = "Héllo 👨‍👩‍👧‍👦!";

var iter = seg.graphemes(text);
while (iter.next()) |cluster| {
    // cluster is []const u8 — a slice into `text` covering one grapheme cluster
    std.debug.print("[{s}]\n", .{cluster});
}

// Output:
// [H][é][l][l][o][ ][👨‍👩‍👧‍👦][!]
```

The iterator is zero-allocation. It holds a small state struct and yields byte slices pointing into the input. The input must remain valid for the lifetime of the iterator.

Counting clusters:

```zig
const n = seg.countGraphemes(text);
```

This is `O(n)` in the input length but allocates nothing.

### What counts as one cluster

The full UAX #29 rules are subtle. A short list of cases the iterator handles correctly:

- `é` written as `e + ◌́` (combining acute) is one cluster.
- `g̈̈̈` (a letter with many combining marks) is one cluster, no matter how many marks.
- Family emoji `👨‍👩‍👧‍👦` (four people joined by ZWJ) is one cluster.
- Flag emoji `🇯🇵` (two regional indicators) is one cluster.
- Skin-tone-modified emoji `👋🏽` is one cluster.
- CRLF (`\r\n`) is one cluster.
- Devanagari `ka` plus virama plus consonant is one cluster.
- Hangul `가` whether it's the precomposed syllable or `ᄀ + ᅡ` jamos is one cluster.

Conformance: every line of GraphemeBreakTest.txt is verified on every build.

## Words (UAX #29)

```zig
var iter = seg.words("The quick brown fox.");
while (iter.next()) |word| {
    // word is []const u8
}
```

The word boundary algorithm separates not just by spaces but also at punctuation, between scripts, around emoji, and so on. The returned slices include punctuation and whitespace runs as their own segments; if you only want "word-like" segments, filter the output by checking whether the first codepoint is `Alphabetic` or `Numeric_Type != None`.

Conformance: every line of WordBreakTest.txt is verified on every build.

## Sentences (UAX #29)

```zig
var iter = seg.sentences("Hello world. How are you? I'm fine!");
while (iter.next()) |sentence| {
    // sentence is []const u8, includes trailing whitespace
}
```

Sentence segmentation is heuristic by spec. It will split on `.`, `?`, and `!` followed by whitespace, but it tries (and fails on some inputs) to avoid splitting on abbreviations like `Dr.` or `e.g.`. The algorithm matches what UAX #29 specifies; it is not better than the standard.

Conformance: every line of SentenceBreakTest.txt is verified on every build.

## Line breaks (UAX #14)

This is the iterator for soft-wrapping text. It finds all the positions where a line break is permitted, distinguishing between mandatory breaks (after a newline) and optional breaks (after a space or other line-break opportunity).

```zig
var iter = seg.lineBreaks("Some long text that should wrap.");
while (iter.next()) |opportunity| {
    // opportunity.offset = byte offset in input
    // opportunity.kind = .mandatory or .allowed
}
```

To actually do wrapping, you'd combine this iterator with display width and a target column count. ezicode doesn't ship a wrap-to-column helper because the right implementation depends on your output medium (monospace terminal, proportional font, justified text, etc.). The iterator gives you the break opportunities; you decide which ones to use.

Conformance: every line of LineBreakTest.txt is verified on every build.

## [Performance](https://claude.ai/chat/Performance) characteristics

Rough numbers on the benchmark corpus (see [Performance](Performance) for the full table):

- Grapheme iteration: multi-GiB/s on typical text. ASCII fast path is essentially memcpy speed.
- Word and sentence iteration: similar order of magnitude, slightly slower due to extra property lookups per codepoint.
- Line break iteration: comparable, with the same property-lookup overhead.

All four iterators are zero-allocation and iterator-shaped. You can pause iteration, copy the iterator state, or abandon it without cleanup.

## Common mistakes

**Counting `text.len`.** That's the byte length in UTF-8, not the codepoint count and not the visible character count. For visible character count, use `countGraphemes`.

**Slicing by byte offset without a boundary check.** Cutting UTF-8 mid-character produces invalid bytes. Slicing mid-grapheme-cluster produces visibly broken output. Always slice on grapheme boundaries unless you have a specific reason not to.

**Treating word boundaries as token boundaries for languages without spaces.** UAX #29 word boundaries don't do well on Chinese, Japanese, or Thai, which write without spaces. Those languages need dictionary-based segmentation, which is a CLDR/ICU problem, not a UCD problem. ezicode does what UAX #29 says to do; for CJK/Thai word segmentation, use ICU.

## See also

- [[UAX #29: Unicode Text Segmentation](https://www.unicode.org/reports/tr29/)](https://www.unicode.org/reports/tr29/)
- [[UAX #14: Unicode Line Breaking Algorithm](https://www.unicode.org/reports/tr14/)](https://www.unicode.org/reports/tr14/)
- [[Testing](https://claude.ai/chat/Testing)](Testing): the conformance corpora used for verification