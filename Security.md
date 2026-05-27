# Security Posture

This page tells you, plainly, what ezicode does and does not defend against, and what to do about it. It exists because 0.x libraries get used in production anyway and consumers deserve an honest accounting before that happens.

## TL;DR

ezicode is 0.x. It has not been audited against adversarial input by a third party. Its functions are *designed* to be total over valid Unicode scalars, but the full set of input-reachable `@intCast` and `unreachable` sites in the codebase has not been hand-verified for memory safety under hostile input.

If your application processes untrusted text in a security-sensitive context (parsing user-controlled input that influences security decisions, content filtering, anything where a crafted input could be weaponized), validate the input at your boundary before handing it to ezicode. Or use ICU, which has had decades of adversarial use.

For typical applications that handle Unicode text from generally well-behaved sources (your own files, network text that's already been parsed by another layer, text from trusted databases), ezicode is fine.

## Threat model

The realistic threats for a Unicode library:

**Memory safety violations under hostile input.** A crafted input causes an out-of-bounds read or write, an integer overflow, or a panic that crashes the application. In Zig in `ReleaseSafe` mode, most of these become panics rather than UB. In `ReleaseFast` mode, integer overflow on `@intCast` is undefined behavior; out-of-bounds array indexing is undefined behavior; reaching `unreachable` is undefined behavior. A library compiled into a consumer's `ReleaseFast` binary can introduce real memory unsafety if it has unhandled hostile-input paths.

**Algorithmic denial of service.** A crafted input causes pathologically slow behavior or unbounded memory growth. The streaming Normalizer has explicit bounds (`MAX_DECOMP_LEN`, `MAX_FEED_OUTPUT`) that prevent this. The batch Normalizer can allocate unbounded output if the input contains long compatibility-decomposition expansions; for fully untrusted input, set a max input size.

**Panic-as-DoS.** A hostile input causes a panic, which terminates the process, which is a denial of service for any single-process application. ezicode aims to avoid panics on hostile input by being *total* (returning a defined fallback like `.unknown` or `U+FFFD` rather than panicking on out-of-range data), but this property has not been verified for every input-reachable site.

**Side-channel attacks.** Not in scope. ezicode is not constant-time and is not designed for cryptographic contexts.

## What is total today

The following functions are designed to be total over their input domain:

- All property lookups: return `.unknown` or equivalent for unassigned codepoints.
- Script and Script_Extensions queries: return `.unknown` for codepoints outside the assigned ranges.
- UTF-8 decode in lossy mode: returns `U+FFFD` for any invalid byte sequence.
- All segmentation iterators: terminate on any input and emit well-formed boundaries.

The following functions can fail and return errors:

- UTF-8 decode in strict mode: returns `error.InvalidUtf8` for malformed input.
- Batch normalization: returns `error.OutOfMemory` if allocation fails.
- Full case folding of a string: returns `error.OutOfMemory` if allocation fails.

The following functions can in principle panic if they are reached with input outside their designed domain, though such input should not be reachable through the public API:

- Internal page-table indexing functions when called with codepoints outside `U+0000..U+10FFFF`. These are not public API and the public functions validate before calling them.

## What hasn't been verified

Honesty about gaps:

- **Hand-verification of every input-reachable `@intCast`.** The codebase has hundreds of `@intCast` operations. Most are bounded by prior guards and prove safe by inspection. A small number reach untrusted-data boundaries. The full audit has not been completed.
- **Hand-verification of every `unreachable`.** Many of these guard impossible cases that are genuinely unreachable; some may be reachable on hostile input. Audit not complete.
- **Adversarial fuzzing in CI.** A fuzzer harness exists but is not yet running continuously.
- **Third-party security audit.** None has been done.

## What to do

If you control the input ezicode sees, you don't need to do anything special. Most uses of a Unicode library are like this: you parse some text from your own filesystem or your own database, you call into ezicode to slice or normalize it, you use the result. The library has tests for the cases that matter for correctness; you'd find a bug long before an attacker would.

If you process untrusted text from the network in a security-sensitive context, do one of these:

1. **Validate at your boundary.** Specifically, run `ezicode.encoding.utf8.validate` on incoming bytes before passing them to any other ezicode function. This catches the most likely source of input-reachable bugs (malformed UTF-8) at one well-defined spot.

2. **Cap input size.** Reject inputs above whatever size makes sense for your use case. This caps allocator pressure and bounds worst-case time.

3. **Use ICU instead.** ICU4C has been under adversarial use for decades and has the audit history to back it. If you need the security posture of a mature library, that's where to get it.

4. **File issues.** If you find an input that crashes ezicode or behaves badly, file an issue with the input and the symptom. ezicode is small enough that bug reports get attention quickly.

## What 1.0 will mean

The path to 1.0 includes:

- Completing the input-reachable `@intCast` and `unreachable` audit.
- Wiring fuzzing into CI.
- Documenting the trust boundaries explicitly with `@setRuntimeSafety(true)` annotations at the input-facing functions.
- Stabilizing the API (currently moving between 0.x releases).
- Bidi and root collation feature completion.

Until then, treat ezicode as production-ready for benign input and production-ready-with-validation for adversarial input.