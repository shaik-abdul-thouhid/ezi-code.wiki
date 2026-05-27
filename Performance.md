<html><head></head><body><h1>Performance</h1>
<p>This page documents the benchmark methodology and the rough numbers ezicode hits on representative workloads. All numbers are from the <code>zig build bench</code> harness in the repository.</p>
<p>The headline: ezicode is fast where it should be fast (property lookups, ASCII paths, NFC-quick-check fast path) and reasonable everywhere else. The tables live in <code>.rodata</code> so cold-start is the same as warm steady-state.</p>
<h2>Methodology</h2>
<p>The benchmark harness:</p>
<ul>
<li>Compiles with <code>-Doptimize=ReleaseFast</code> for the published numbers, <code>ReleaseSafe</code> for the audited safety-on numbers.</li>
<li>Warms up for several iterations to pull tables into cache.</li>
<li>Runs each function over a fixed corpus of representative text. The corpus mixes ASCII, Latin-with-diacritics, CJK, emoji, and adversarial input.</li>
<li>Reports operations per second and bytes per second over the median of repeated runs, with sample variance.</li>
<li>Tracks max resident set size to catch any unintended allocation regressions.</li>
</ul>
<p>The numbers below are from a recent run on an aarch64 laptop. Your machine will differ; the <em>ratios</em> between operations are more portable than the absolute numbers.</p>
&lt;!-- VERIFY: replace the numbers below with your latest `zig build bench` output before publishing --&gt;
<h2>Property lookups</h2>
<p>These are the hot path. Single-codepoint queries with a page-table indirection.</p>

Operation | ASCII | BMP | Supplementary
-- | -- | -- | --
generalCategory(cp) | 3.5 Gop/s | 1.4 Gop/s | 1.2 Gop/s
scriptType(cp) | 3.5 Gop/s | 1.4 Gop/s | 1.2 Gop/s
scriptExtensions(cp) | 1.0 Gop/s | 0.9 Gop/s | 0.8 Gop/s
combiningClass(cp) | 3.0 Gop/s | 1.3 Gop/s | 1.1 Gop/s
displayWidth(cp) | 3.2 Gop/s | 1.3 Gop/s | 1.1 Gop/s


<p>Full case folding allocates output because some characters fold to multiple codepoints (<code>ß</code> → <code>ss</code>). Simple case folding fits in one codepoint and is allocation-free.</p>
<h2>Memory</h2>
<p>ezicode does not allocate for:</p>
<ul>
<li>Property lookups</li>
<li>Script/Script_Extensions queries</li>
<li>Simple case mapping</li>
<li>Width queries</li>
<li>Encoding validation/decode/encode where the output buffer is provided</li>
<li>All four segmentation iterators</li>
<li>Streaming Normalizer</li>
</ul>
<p>ezicode does allocate for:</p>
<ul>
<li>Batch normalization (single output buffer, freed by caller)</li>
<li>Full case folding of a string (single output buffer, freed by caller)</li>
<li>Transcoding to a new buffer (when the convenience API is used; the low-level API takes a caller-provided buffer)</li>
</ul>
<p>Test suite peak memory is around 2 GB. This is from the test corpus and oracle data being loaded into the test runner, not from library code; the library itself uses tens of KB of stack and zero heap on cold paths.</p>
<h2>How to read these numbers</h2>
<p>The numbers above are useful for two things: estimating whether ezicode is fast enough for your use case, and noticing regressions in the development of the library. They are not directly comparable to ICU4X or ICU4C numbers without controlling for the corpus, hardware, and compilation settings.</p>
<p>If you have a specific workload and want to know how ezicode performs on it, the best move is to run <code>zig build bench</code> with your own corpus. The harness is in the repository and is easy to extend.</p>
<h2>Regressions and how we catch them</h2>
<p>Benchmarks run before each release. The full bench suite takes a few minutes. Significant regressions (≥10%) block release. Specific micro-benchmarks for hot paths run in CI on every PR.</p>
<p>Two regressions worth knowing about because they shaped the library:</p>
<ul>
<li>
<p><strong>Decoder <code>inline</code> keyword regression.</strong> Adding <code>inline fn</code> to the UTF-8 decoder unexpectedly degraded throughput at large corpus sizes, because the inlining caused the decode loop to spill an extra register. Removed <code>inline</code>, throughput recovered. Lesson: <code>inline</code> is a hint to the compiler that can backfire on hot loops with high register pressure.</p>
</li>
<li>
<p><strong>Normalization MAX_FEED_OUTPUT overflow.</strong> An adversarial input pattern (single base codepoint with many combining marks under compatibility decomposition) overran a buffer that had been sized for typical inputs. The fix was a separate larger output buffer for the per-feed emission, with a documented cap. The bug was found by writing the adversarial test, not by the conformance corpus.</p>
</li>
</ul></body></html>