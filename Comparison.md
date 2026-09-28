<html><head></head><body><h1>Comparison</h1>
<p>There are other Unicode libraries you might choose instead of ezicode. This page is an honest attempt to lay out the alternatives and where each one is the better choice.</p>
<p>I built ezicode and I think it's good, but I don't think it's strictly better than its peers. They've all made different tradeoffs and which one fits depends on your project. If after reading this you pick something else, that's fine; the goal is to be in the right Unicode library, not necessarily in mine.</p>
<h2>The shortlist</h2>
<p>The libraries worth comparing against:</p>
<ul>
<li><strong><a href="https://codeberg.org/atman/zg">zg</a></strong> — Zig, modular, runtime-init tables. Used by Ghostty.</li>
<li><strong><a href="https://github.com/ringtailsoftware/uucode">uucode</a></strong> — Zig, runtime-init, build-time configurable, has character names.</li>
<li><strong>ICU4X</strong> — Rust, comprehensive, includes CLDR. The reference modern implementation.</li>
<li><strong>ICU4C</strong> — C/C++, ancient, comprehensive, what everyone in industry actually links against.</li>
</ul>
<h2>Feature matrix</h2>

Capability | ezicode | zg | uucode | ICU4X | ICU4C
-- | -- | -- | -- | -- | --
Codepoint properties | ✅ | ✅ | ✅ | ✅ | ✅
Character names | ❌ | ❌ | ✅ | ✅ | ✅
UTF-8 | ✅ | ✅ | ✅ | ✅ | ✅
UTF-16 + transcoding | ✅ | ❌ | ❌ | ✅ | ✅
UTF-32 + transcoding | ✅ | ❌ | ❌ | ✅ | ✅
Grapheme segmentation | ✅ | ✅ | ✅ | ✅ | ✅
Word segmentation | ✅ | ✅ | ❌ | ✅ | ✅
Sentence segmentation | ✅ | ❌ | ❌ | ✅ | ✅
Line break (UAX #14) | ✅ | ❌ | ❌ | ✅ | ✅
Normalization (all 4 forms) | ✅ | ✅ | ❌ | ✅ | ✅
Streaming normalization (zero-alloc) | ✅ | ❌ | ❌ | ❌ | ❌
Case folding | ✅ | ✅ | ✅ | ✅ | ✅
Locale casing (tr/az/lt) | ✅ | partial | partial | ✅ | ✅
Display width | ✅ | ✅ | ✅ | ❌ | ❌
Script + Script_Extensions | ✅ | ✅ | ✅ | ✅ | ✅
Bidi (UAX #9) | ❌ | ❌ | ❌ | ✅ | ✅
Collation root (UCA) | ❌ | ❌ | ❌ | ✅ | ✅
Locale collation (tailored) | ❌ | ❌ | ❌ | ✅ | ✅
Date/time/number formatting | ❌ | ❌ | ❌ | ✅ | ✅
Transliteration | ❌ | ❌ | ❌ | ✅ | ✅
Zero-setup (no init step) | ✅ | ❌ | ❌ | partial | ❌
Zero-allocation queries | ✅ | partial | partial | partial | ❌
Conformance test suite published | ✅ | partial | partial | ✅ | ✅
Unicode version | 18 | 16 | 16 | 17 | 16


<p>The columns above the bidi/collation rows are the UCD layer. Everything below is CLDR or specialized. ezicode does the UCD layer well and stops there; ICU does both and is correspondingly larger.</p>
<h2>When to use which</h2>
<h3>Use ezicode if</h3>
<ul>
<li>You're writing Zig and want the UCD layer with no runtime init.</li>
<li>You want zero allocation for property/script/width queries.</li>
<li>You want streaming normalization without an allocator.</li>
<li>You want full conformance against the UCD test corpora.</li>
<li>You're okay with a larger compiled binary in exchange for the above.</li>
</ul>
<h3>Use zg if</h3>
<ul>
<li>You want runtime-modular property data (load only what you need at runtime).</li>
<li>You're already using Ghostty's ecosystem or otherwise on a path where zg is the natural choice.</li>
<li>You're on Unicode 16 and not concerned about upgrading immediately.</li>
<li>You want a stable, battle-tested 1.0 library; ezicode is still 0.x and not API-stable.</li>
</ul>
<h3>Use uucode if</h3>
<ul>
<li>You need character name lookup (ezicode and zg don't have this).</li>
<li>You want build-time-configurable property tables to trim binary size aggressively.</li>
<li>You're integrating with terminal-style code where uucode has prior art.</li>
</ul>
<h3>Use ICU4X if</h3>
<ul>
<li>You're writing Rust.</li>
<li>You need CLDR features: locale-aware date/number/currency formatting, plural rules, calendars.</li>
<li>You need collation with locale tailoring.</li>
<li>You need bidi (until ezicode ships it).</li>
</ul>
<h3>Use ICU4C if</h3>
<ul>
<li>You're writing C or C++.</li>
<li>You need the largest possible feature surface and don't care about binary size.</li>
<li>You're integrating with an existing system that already links against it.</li>
</ul>
<h3>Use both ezicode and ICU</h3>
<p>This is also a reasonable answer if you're in Zig. Use ezicode as the UCD character layer in your application (fast property lookups, segmentation, normalization, no runtime init) and write a thin wrapper around ICU4X or ICU4C for the locale-formatting layer above it. That's what I'd do on a real production project.</p>
<h2>Where ezicode is honestly weaker</h2>
<p>Three areas where the alternatives have a real lead:</p>
<p><strong>Maturity.</strong> zg has been around longer and is used by Ghostty in production. ICU has been around forever and runs essentially everything that handles text in industry. ezicode is 0.x and hasn't been pressure-tested by widespread use yet.</p>
<p><strong>Stability.</strong> The ezicode API is moving. There are at least two open questions about error sets and naming that may produce breaking changes between 0.x releases. ICU's API has been stable for decades. zg is approaching API stability.</p>
<p><strong>Ecosystem.</strong> ICU has bindings into every language. zg has integration into Ghostty and other Zig projects. ezicode is new and nobody depends on it yet.</p>
<p>If any of those matters for your project, lean toward the alternatives.</p>
<h2>Where ezicode is honestly stronger</h2>
<p>Three areas where ezicode has a real lead today:</p>
<p><strong>Allocation discipline.</strong> ezicode is the only library on the list with truly zero-allocation streaming normalization. For property lookups, ezicode is allocator-free across the board where the alternatives sometimes take an allocator parameter. For embedded or memory-constrained Zig projects, this is the biggest single differentiator.</p>
<p><strong>Algorithmic coverage in Zig.</strong> ezicode has sentence segmentation and line breaking; zg and uucode do not. If you need either of those algorithms in Zig and don't want to bind to ICU, ezicode is currently the only option.</p>
<p><strong>Unicode version.</strong> ezicode is on Unicode 18. zg and uucode are on Unicode 16 as of this writing. ICU4C is typically a release behind. For projects that need the latest character coverage, this matters.</p>
<p><strong>Conformance rigor.</strong> Every algorithm with an official conformance test file has every row of that file verified on every build. Adversarial inputs (Zalgo, malformed UTF-8, Stream-Safe violations) are included beyond the standard's own tests. The test suite is published and runnable. zg and uucode test thoroughly but don't run the full external corpora on every build in the same way.</p>
<h2>TL;DR</h2>
<p>If you're in Zig and you need Unicode at the character layer, ezicode is the most complete current option. If you also need locale formatting or you need a 1.0-stable library <em>today</em>, look at ICU or zg respectively. If you're in another language, ICU is what you want.</p></body></html># Comparison

There are other Unicode libraries you might choose instead of ezicode. This page is an honest attempt to lay out the alternatives and where each one is the better choice.

I built ezicode and I think it's good, but I don't think it's strictly better than its peers. They've all made different tradeoffs and which one fits depends on your project. If after reading this you pick something else, that's fine; the goal is to be in the right Unicode library, not necessarily in mine.

## The shortlist

The libraries worth comparing against:

- **[[zg](https://codeberg.org/atman/zg)](https://codeberg.org/atman/zg)** — Zig, modular, runtime-init tables. Used by Ghostty.
- **[[uucode](https://github.com/ringtailsoftware/uucode)](https://github.com/ringtailsoftware/uucode)** — Zig, runtime-init, build-time configurable, has character names.
- **ICU4X** — Rust, comprehensive, includes CLDR. The reference modern implementation.
- **ICU4C** — C/C++, ancient, comprehensive, what everyone in industry actually links against.

## Feature matrix

| Capability | ezicode | zg | uucode | ICU4X | ICU4C |
|---|---|---|---|---|---|
| Codepoint properties | ✅ | ✅ | ✅ | ✅ | ✅ |
| Character names | ❌ | ❌ | ✅ | ✅ | ✅ |
| UTF-8 | ✅ | ✅ | ✅ | ✅ | ✅ |
| UTF-16 + transcoding | ✅ | ❌ | ❌ | ✅ | ✅ |
| UTF-32 + transcoding | ✅ | ❌ | ❌ | ✅ | ✅ |
| Grapheme segmentation | ✅ | ✅ | ✅ | ✅ | ✅ |
| Word segmentation | ✅ | ✅ | ❌ | ✅ | ✅ |
| Sentence segmentation | ✅ | ❌ | ❌ | ✅ | ✅ |
| Line break (UAX #14) | ✅ | ❌ | ❌ | ✅ | ✅ |
| Normalization (all 4 forms) | ✅ | ✅ | ❌ | ✅ | ✅ |
| Streaming normalization (zero-alloc) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Case folding | ✅ | ✅ | ✅ | ✅ | ✅ |
| Locale casing (tr/az/lt) | ✅ | partial | partial | ✅ | ✅ |
| Display width | ✅ | ✅ | ✅ | ❌ | ❌ |
| Script + Script_Extensions | ✅ | ✅ | ✅ | ✅ | ✅ |
| Bidi (UAX #9) | ❌ | ❌ | ❌ | ✅ | ✅ |
| Collation root (UCA) | ❌ | ❌ | ❌ | ✅ | ✅ |
| Locale collation (tailored) | ❌ | ❌ | ❌ | ✅ | ✅ |
| Date/time/number formatting | ❌ | ❌ | ❌ | ✅ | ✅ |
| Transliteration | ❌ | ❌ | ❌ | ✅ | ✅ |
| Zero-setup (no init step) | ✅ | ❌ | ❌ | partial | ❌ |
| Zero-allocation queries | ✅ | partial | partial | partial | ❌ |
| Conformance test suite published | ✅ | partial | partial | ✅ | ✅ |
| Unicode version | 18 | 16 | 16 | 17 | 16 |

The columns above the bidi/collation rows are the UCD layer. Everything below is CLDR or specialized. ezicode does the UCD layer well and stops there; ICU does both and is correspondingly larger.

## When to use which

### Use ezicode if
- You're writing Zig and want the UCD layer with no runtime init.
- You want zero allocation for property/script/width queries.
- You want streaming normalization without an allocator.
- You want full conformance against the UCD test corpora.
- You're okay with a larger compiled binary in exchange for the above.

### Use zg if
- You want runtime-modular property data (load only what you need at runtime).
- You're already using Ghostty's ecosystem or otherwise on a path where zg is the natural choice.
- You're on Unicode 16 and not concerned about upgrading immediately.
- You want a stable, battle-tested 1.0 library; ezicode is still 0.x and not API-stable.

### Use uucode if
- You need character name lookup (ezicode and zg don't have this).
- You want build-time-configurable property tables to trim binary size aggressively.
- You're integrating with terminal-style code where uucode has prior art.

### Use ICU4X if
- You're writing Rust.
- You need CLDR features: locale-aware date/number/currency formatting, plural rules, calendars.
- You need collation with locale tailoring.
- You need bidi (until ezicode ships it).

### Use ICU4C if
- You're writing C or C++.
- You need the largest possible feature surface and don't care about binary size.
- You're integrating with an existing system that already links against it.

### Use both ezicode and ICU
This is also a reasonable answer if you're in Zig. Use ezicode as the UCD character layer in your application (fast property lookups, segmentation, normalization, no runtime init) and write a thin wrapper around ICU4X or ICU4C for the locale-formatting layer above it. That's what I'd do on a real production project.

## Where ezicode is honestly weaker

Three areas where the alternatives have a real lead:

**Maturity.** zg has been around longer and is used by Ghostty in production. ICU has been around forever and runs essentially everything that handles text in industry. ezicode is 0.x and hasn't been pressure-tested by widespread use yet.

**Stability.** The ezicode API is moving. There are at least two open questions about error sets and naming that may produce breaking changes between 0.x releases. ICU's API has been stable for decades. zg is approaching API stability.

**Ecosystem.** ICU has bindings into every language. zg has integration into Ghostty and other Zig projects. ezicode is new and nobody depends on it yet.

If any of those matters for your project, lean toward the alternatives.

## Where ezicode is honestly stronger

Three areas where ezicode has a real lead today:

**Allocation discipline.** ezicode is the only library on the list with truly zero-allocation streaming normalization. For property lookups, ezicode is allocator-free across the board where the alternatives sometimes take an allocator parameter. For embedded or memory-constrained Zig projects, this is the biggest single differentiator.

**Algorithmic coverage in Zig.** ezicode has sentence segmentation and line breaking; zg and uucode do not. If you need either of those algorithms in Zig and don't want to bind to ICU, ezicode is currently the only option.

**Unicode version.** ezicode is on Unicode 18. zg and uucode are on Unicode 16 as of this writing. ICU4C is typically a release behind. For projects that need the latest character coverage, this matters.

**Conformance rigor.** Every algorithm with an official conformance test file has every row of that file verified on every build. Adversarial inputs (Zalgo, malformed UTF-8, Stream-Safe violations) are included beyond the standard's own tests. The test suite is published and runnable. zg and uucode test thoroughly but don't run the full external corpora on every build in the same way.

## TL;DR

If you're in Zig and you need Unicode at the character layer, ezicode is the most complete current option. If you also need locale formatting or you need a 1.0-stable library *today*, look at ICU or zg respectively. If you're in another language, ICU is what you want.