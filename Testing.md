<html><head></head><body><h1>Testing</h1>
<p>ezicode takes testing seriously because Unicode is the kind of domain where being wrong is detectable down to the codepoint. Every algorithm that has an official conformance test corpus published by the Unicode Consortium is verified against the full corpus on every build. Several algorithms also have hostile adversarial inputs beyond the standard's own tests.</p>
<p>This page documents what's tested, how it's tested, and how to run the suite.</p>
<h2>The numbers</h2>
<ul>
<li><strong>486 test blocks</strong> as of writing</li>
<li><strong>~9,200 lines of test code</strong> across inline tests in source files and dedicated test files</li>
<li><strong>~26 seconds</strong> to run the full suite in <code>ReleaseSafe</code> mode</li>
<li><strong>Six UCD conformance corpora</strong> validated row-by-row on every build</li>
<li><strong>Every-codepoint walks</strong> for properties, scripts, normalization quick-check, and others</li>
</ul>
<p>The test code is about 46% of the hand-written codebase by lines. That ratio is in the normal range for a library with this much conformance work, and substantially less than rigorous test-heavy projects like SQLite. Each test block is short because most of the assertions live inside <code>while (cp &lt;= 0x10FFFF)</code> loops, which produce millions of effective comparisons per test block.</p>
<h2>Conformance corpora</h2>
<p>These six files from the official Unicode test suite are checked row-by-row on every test run:</p>

Corpus | Algorithm | Rows
-- | -- | --
GraphemeBreakTest.txt | UAX #29 grapheme clusters | ~600
WordBreakTest.txt | UAX #29 words | ~1,800
SentenceBreakTest.txt | UAX #29 sentences | ~500
LineBreakTest.txt | UAX #14 line breaks | ~7,500
NormalizationTest.txt | UAX #15 normalization | ~18,000
ScriptExtensions.txt | UAX #24 script extensions | every codepoint


<p>The tests parse each file at test time, drive each row through ezicode, and compare the result against the expected value. If a single row fails, the test fails with the exact codepoint sequence and the diff.</p>
<p>NormalizationTest.txt is the largest. Each row produces eight assertions (NFC/NFD/NFKC/NFKD × batch/streaming), so the file contributes ~144,000 effective comparisons in one test block.</p>
<h2>Every-codepoint walks</h2>
<p>For properties that should be defined over the entire codespace, the tests walk every codepoint from <code>U+0000</code> to <code>U+10FFFF</code> and check:</p>
<ul>
<li>Property lookups return values within the expected enum domain.</li>
<li>The output of derived-property functions matches the UCD-provided derived data file directly.</li>
<li>Round-trip properties (decompose then recompose) produce the original codepoint, for every codepoint in the recomposable subset.</li>
<li>Hangul syllables compose and decompose correctly across the full Hangul syllable range.</li>
<li>Encoding (UTF-8 / UTF-16 / UTF-32) round-trips every valid scalar.</li>
</ul>
<p>Each of these walks is <code>1,114,112</code> iterations per test, with one or more assertions per iteration. The test count of 486 understates the effective assertion count by orders of magnitude; the actual number of equality checks per test run is in the tens of millions.</p>
<h2>Adversarial input</h2>
<p>The standard's tests cover <em>correct</em> behavior on well-formed input. They don't cover hostile input by design — that's not what conformance is for. ezicode adds a separate adversarial test layer:</p>
<p><strong>Zalgo combining-mark stress</strong> — six inputs at increasing severity:</p>
<ul>
<li>light: 25 combining marks across 5 base characters (Stream-Safe)</li>
<li>medium: 84 marks across 8 bases (Stream-Safe)</li>
<li>heavy: 210 marks across 7 bases (at the Stream-Safe boundary)</li>
<li>savage: 744 marks across 14 bases (decisively non-Stream-Safe)</li>
<li>ascii-punct: 120 marks across punctuation characters (tests grapheme rules for non-letter bases)</li>
<li>single: 150 marks on a single base character (worst-case single-run input)</li>
</ul>
<p>These exercise canonical reordering, grapheme cluster collapse, and the Stream-Safe boundary handling in the streaming Normalizer.</p>
<p><strong>Malformed UTF-8</strong> — inputs with overlong sequences, lone continuation bytes, truncated sequences, surrogates encoded as UTF-8. The decoder is expected to either reject (strict mode) or substitute U+FFFD (lossy mode) per WHATWG spec.</p>
<p><strong>Empty and minimum-sized inputs</strong> — empty strings, single-codepoint strings, single-byte strings, single-grapheme strings, and so on.</p>
<p><strong>Boundary codepoints</strong> — <code>U+0000</code>, <code>U+007F</code>, <code>U+0080</code>, <code>U+07FF</code>, <code>U+0800</code>, <code>U+FFFF</code>, <code>U+10000</code>, <code>U+10FFFF</code>. These tend to surface off-by-one bugs in encoding boundaries.</p>
<h2>How to run</h2>
<pre><code class="language-bash"># fast: spot tests for quick edit loops
zig build test-fast

# full conformance: every UCD corpus, every-codepoint walks, adversarial inputs
zig build test

# release-mode tests with safety checks on
zig build test -Doptimize=ReleaseSafe

# verbose summary
zig build test --summary all
</code></pre>
<p>A typical run in <code>ReleaseSafe</code> looks like:</p>
<pre><code>Build Summary: 11/11 steps succeeded; 486/486 tests passed
test success
├─ run test 1 pass (1 total) 6ms
├─ run test 56 pass (56 total) 15ms
├─ run test 141 pass (141 total) 20ms
├─ run test 26 pass (26 total) 4ms
└─ run test 262 pass (262 total) 26s
</code></pre>
<p>The 262-test bucket is the heavy one; it includes the every-codepoint walks and full NormalizationTest.txt sweeps. Most of the time goes there.</p>
<h2>What this doesn't test</h2>
<p>Honesty about gaps:</p>
<ul>
<li><strong>No fuzzing in CI as of this writing.</strong> A simple fuzzer harness exists but is not yet wired into continuous testing. Adversarial fuzzing for the encoding layer specifically is a planned addition.</li>
<li><strong>No memory leak testing across the full suite.</strong> Individual normalization tests verify allocator behavior, but a coverage sweep against <code>std.testing.allocator</code> for every allocating function is on the to-do list.</li>
<li><strong>No multithreaded stress testing.</strong> ezicode's tables are immutable and the iterators don't share state, so thread safety should hold by construction. It hasn't been adversarially tested.</li>
<li><strong>No long-running soak tests.</strong> The suite is bounded; no test runs longer than 30 seconds. Long-soak runs over hours of input are not part of CI.</li>
</ul>
<h2>How to add a test</h2>
<p>For a new corner case you've found:</p>
<pre><code class="language-zig">test "&lt;descriptive name&gt;" {
    const input = "..."; // the problematic input
    const expected = ...; // what the library should produce
    const actual = try myFunction(input);
    try std.testing.expectEqual(expected, actual);
}
</code></pre>
<p>Inline tests live next to the code they test, in the same <code>.zig</code> file. Conformance tests against external corpora live in dedicated test files under <code>src/</code> and <code>tests/</code>. The convention is: spot tests inline; corpus-driven tests in dedicated files.</p>
<p>When you find a real bug, write the test for it before the fix, then make the test pass with the fix. This was the workflow for the <code>MAX_FEED_OUTPUT</code> overflow that was found via adversarial Zalgo input: the test came first, exposed the bug, the fix landed, the test now guards against regression.</p></body></html>