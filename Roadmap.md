# Roadmap

This page documents what's planned for ezicode and the rough sequencing. It's not a release schedule. I work on this when I work on this; dates are not guaranteed.

The high-level goal: complete the UCD surface, stabilize the API, ship 1.0. Then maintain it against new Unicode releases.

## Now

**Bidi (UAX #9).** The Unicode Bidirectional Algorithm. Closed and gradable like the line breaker, smaller in scope than collation, has a public conformance corpus (BidiTest.txt + BidiCharacterTest.txt). This finishes the text-handling core.

## Next

**Root collation (UTS #10).** The Unicode Collation Algorithm using the Default Unicode Collation Element Table (DUCET) only. Locale tailoring is CLDR and out of scope; ezicode's job stops at the root algorithm. Depends on normalization (already done). Conformance via CollationTest.txt.

## After 1.0

**API stabilization.** The 0.x API is moving. Error sets, naming conventions, and a few module layout choices are still being settled. 1.0 will lock these.

**Documentation completeness.** Every public function gets a doc comment with at least one example. Wiki pages exist for every algorithm.

**Performance polish.** Profile-guided opportunities, especially in the segmentation iterators where there's likely room. Not blocking 1.0.

## Maintenance forever

**Annual Unicode releases.** Unicode releases yearly in September. Each release adds codepoints, may add scripts, occasionally adds break-test rules. The codegen pipeline makes the data update mostly mechanical, but each release needs the conformance corpora re-run and any new break rules implemented.

**Bug fixes.** Adversarial reports get prioritized over feature requests.

## Out of scope (current and forever)

These will not happen in ezicode. They're listed so you know not to wait for them:

**Character names.** Skipped by design. The data is large (~400-500 KB compressed) and used only for human-readable display, which is a niche application. If you need it, a small companion library could be built using the same generator infrastructure ezicode already has.

**CLDR features.** Dates, numbers, currencies, plurals, calendars, units, locale-tailored collation, locale-tailored casing beyond tr/az/lt, message formatting. Wrap ICU4X or ICU4C for these.

**Transliteration.** ICU does this; ezicode won't.

**Regex.** Out of scope. Zig's ecosystem could use a comptime regex library and ezicode's property tables would be a natural foundation, but that's a separate project.

**A C ABI.** ezicode is a Zig library. If you need a C-callable Unicode library, link against ICU4C.

## Tracking issues

GitHub issues track the active items. Items marked `roadmap` are formal commitments; items marked `maybe` are under consideration but not promised.

## Honest assessment

Ezicode is built by one person in evenings and weekends. The pace is what it is. If the bidi implementation lands in a month, great; if it takes three, also fine. Open-source maintenance is a marathon and I'm trying not to sprint at the wrong moments.

If you depend on ezicode and you need a specific feature on a specific timeline, the right move is to file an issue, fork the repo, or contribute. The standards are public, the data is open, the test corpora are available. Contributions that come with conformance tests are most welcome.