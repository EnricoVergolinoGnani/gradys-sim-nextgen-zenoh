# Zenoh key expressions: grammar and matching options

Research for issue #3 ("Zenoh key-expression grammar and matching options"). This note lists facts only. It does not choose between the options.

Researched 2026-12-02. Primary sources, pinned:

- **[RFC]** Key Expressions RFC, `eclipse-zenoh/roadmap` @ `4eed475`: <https://github.com/eclipse-zenoh/roadmap/blob/4eed475313c5f747d2acba0324b5f5abb7f671d1/rfcs/ALL/Key%20Expressions.md>
- **[DOCS]** zenoh.io manual, "Abstractions": <https://zenoh.io/docs/manual/abstractions/>
- **[RS]** Reference implementation, crate `zenoh-keyexpr`, `eclipse-zenoh/zenoh` @ `c244dd2` (2026-12-01), directory `commons/zenoh-keyexpr/src/key_expr/`: <https://github.com/eclipse-zenoh/zenoh/tree/c244dd2ced40d7d9db41180783ea0ab9605e9097/commons/zenoh-keyexpr/src/key_expr>
  - `borrowed.rs` (validation, error enum, `intersects`/`includes`/`relation_to`, validity test cases)
  - `canon.rs` (canonizer and canon test cases)
  - `intersect/classical.rs` (default intersector)
  - `include.rs` (default includer)
  - `tests.rs` (intersection and inclusion test vectors)
- **[PYPI]** `eclipse-zenoh` on PyPI, JSON API, latest = 1.10.2 (uploaded 2026-10-28): <https://pypi.org/pypi/eclipse-zenoh/json>
- **[PYI]** Type stubs shipped in the `eclipse-zenoh` 1.10.2 wheel (`zenoh/__init__.pyi`, `class KeyExpr`, `class SetIntersectionLevel`)

---

## 1. Grammar

### 1.1 Keys

- A **key** is a `/`-separated list of chunks. Each chunk is a non-empty UTF-8 string that cannot contain `*`, `$`, `?` or `#` [RFC "Preface"; DOCS "Key"].
- So a key cannot start or end with `/` and cannot contain `//` [RFC footnote 1; DOCS].
- A **key expression (KE)** stands for a set of keys. Every key is also a valid KE [RFC "The basics"].

### 1.2 Wild chunks

| Token | Meaning | Where it can appear | Source |
|---|---|---|---|
| `*` | Exactly one chunk with any value, like the regex `[^/]+` | Only as a whole chunk, with `/` or the string edge on each side | RFC "`*`: single wild"; DOCS |
| `**` | Any number of chunks, **including zero**, with any values | Only as a whole chunk | RFC "`**`: double wild"; DOCS |
| `$*` | Inside a chunk, like the regex `[^/]*`, so it can match an empty substring | Anywhere inside a chunk, with any characters around it | RFC "`$*` the sub-chunk equivalent of `*`"; DOCS |

Because `**` can match zero chunks, `ab/**` includes `ab` [RS `tests.rs`: `includes("ab/**", "ab")`].

`$*` is the only DSL defined so far. DSLs follow the pattern `$<DSL_ID><DSL_CONTENT>` [RFC "Extensibility: DSLs"]. The RFC and the docs both warn that `$*` costs more than `*` [RFC "Note on DSLs"; DOCS].

### 1.3 Verbatim chunks (`@`), new in Zenoh 0.11.0

- A chunk that **starts with `@`** is verbatim: **only an identical chunk can match it**. `*`, `**` and `$*` never match a verbatim chunk [RFC "Verbatim chunks"].
- Example from the RFC: none of `my-api/@v1/**`, `my-api/@v2/**`, `my-api/*/**`, `my-api/@$*/**` and `my-api/**` intersect with each other.
- This makes a "hermetic namespace": no KE matches keys both inside and outside of it. Zenoh's own admin space uses `@` [RFC "Namespaces", "Adminspace"].
- Edge cases from the reference tests [RS `tests.rs`]:
  - `@a/**` intersects `@a` and includes `@a`, because `**` matches zero chunks.
  - `@a/**` does not intersect `@a/@b`.
  - `**/@a` intersects `@a`.
- The validator does **not** check `@` in any special way. `@` only changes matching [RS `borrowed.rs` `TryFrom<&str>`].

### 1.4 Validity: the exact rules the reference validator enforces

From `KeyExprError` and `TryFrom<&str> for &keyexpr` in [RS `borrowed.rs`]:

| Error (errno) | Rule | Rejected example (from the `test_case` list) |
|---|---|---|
| `EmptyChunk` (-4) | The KE cannot be empty and cannot have a leading `/`, a trailing `/` or `//` | `""`, `/demo/example/test`, `demo/example/test/`, `demo//test` |
| `StarInChunk` (-5) | `*` can only come right after `/` or `$`, or start the string. `*` and `**` must fill the whole chunk | `demo/exam*ple/test` |
| `SingleStarAfterDoubleStar` (-2) | `**/*` is not canonical | `demo/**/*/test` |
| `DoubleStarAfterDoubleStar` (-3) | `**/**` is not canonical | `demo/**/**/test` |
| `UnboundDollar` (-8) | `$` must be followed by `*` | `demo/$/test` |
| `DollarAfterDollar` (-6) | `$*` cannot be followed by `$`, so `$*$*` is not canonical | `demo/example$*$*/test`, `demo/example$*$/test` |
| `LoneDollarStar` (-1) | A chunk that is only `$*` is not canonical. It must be written `*` | `demo/$*/test`, `demo/$*` |
| `SharpOrQMark` (-7) | `#` and `?` are not allowed (`?` separates the KE from the parameters in a Selector) | `demo/example#/test`, `demo/example?/test` |

These are accepted: `demo/*`, `demo/**`, `demo/*/*/test`, `demo/*/**/test`, `demo/example$*/test`, `demo/example$*-$*/test`, `demo/example$*`.

Note that **only the canonical form is valid**. Non-canonical strings are rejected, not quietly fixed. A non-canonical KE that reaches a Zenoh network makes the next router drop the message and close the connection [RFC "Canon forms"].

### 1.5 Canonical form

The RFC defines canonization as a rewrite loop that runs until no rule applies [RFC "Canon forms"; DOCS "Canon forms"]:

1. Any run of `$*`s becomes one `$*`.
2. Any run of `**` chunks becomes one `**` chunk.
3. A chunk that is only `$*` becomes `*`.
4. `**/*` becomes `*/**`.

Rule 4 together with rule 2 means a mixed run of wilds becomes all the `*`s followed by one `**`. For example, `hello/**/*` becomes `hello/*/**` [RS `canon.rs` tests].

Why it exists: **unicity**. For any set of keys there is at most one valid KE string, so **string equality equals set equality** for valid KEs [RFC "The basics"]. The reference `includes` starts with a string-equality shortcut, and `relation_to` uses `==` to detect `Equals` [RS `include.rs`, `borrowed.rs`].

The API has two ways in. The strict constructor (`KeyExpr(s)` / `keyexpr::new`) rejects non-canonical input. `autocanonize` canonizes first and then validates. `autocanonize` still rejects input that canonizing cannot fix, such as `/a/b`, `a/b/` or `a/b/*$*` [RS `canon.rs` `canonizer` test; PYI].

### 1.6 Relations: intersection and inclusion

A KE stands for a set of keys, and relations are set relations [RFC "The basics"]:

- **Intersects(A, B)**: at least one key is in both A and B. The relation is symmetric. Zenoh uses it to route data. It decides whether an operation on B concerns values addressed by A.
- **Includes(A, B)**: every key of B is also in A. Inclusion implies intersection. If A includes B and B includes A, then A = B.
- **Disjoint**: no key is in both.
- The reference API gives `intersects`, `includes` and (behind the `unstable` feature) `relation_to`, which returns `SetIntersectionLevel` ∈ {`Disjoint` < `Intersects` < `Includes` < `Equals`} [RS `borrowed.rs`]. zenoh-python exposes the same methods. `relation_to` is marked `@_unstable` there [PYI].

Worked examples from the RFC:

- `a/*/b` includes `a/c/b`. It intersects `*/a/b` and `*/*/*`. It is disjoint from `a/*/c`, `a/hi/there/b` and `a/hi/*/b`.
- `a/**/b` includes `a/b`, `a/*/b`, `a/*/**/b` and `a/**/c/**/b`. It intersects `**/b` and `a/**`. It is disjoint from `a/**/b/c`.
- `a/c$*/b` includes `a/cool/b`. It intersects `a/*/b` and `a/$*c/b`. It is disjoint from `a/uncool/b`.

### 1.7 How the reference algorithms work

- **Intersection** (`ClassicIntersector`, [RS `intersect/classical.rs`], 136 lines including the licence header). Split both KEs on `/` and walk them chunk by chunk:
  - `**` tries two moves: let `**` consume the other side's current chunk, or drop the `**` (it matched zero chunks). It cannot consume a verbatim chunk.
  - A `**` at the very end matches whatever remains, unless that remainder contains a verbatim chunk.
  - Two chunks intersect if they are equal. Otherwise, if either one is verbatim they do not. Otherwise they intersect if either one is `*`, or if a small recursive `$*` matcher (`star_dsl_intersect`) accepts them.
  - The recursion can be exponential in the worst case. Nothing is memoized.
- **Inclusion** (`LTRIncluder`, [RS `include.rs`], 104 lines). A left-to-right walk with the same treatment of `**` and verbatim chunks:
  - A right-hand `**` can only be included by a left-hand `**`.
  - For a left chunk that contains `$*`, split it on `$*`. Then check prefix, suffix and the middle pieces in order, treating the right chunk as literal text.

---

## 2. Option A: pure-Python reimplementation

### 2.1 Size (measured)

To get a real size instead of a guess, I wrote a throwaway port of validation, canonization, `intersects` and `includes` that follows the Rust algorithms above. It is **139 non-blank, non-comment lines of Python**, standard library only (`re`). It is not committed. It lived in a scratchpad.

I checked it against zenoh-python 1.10.2 on Windows, CPython 3.13.5:

| Check | Cases | Mismatches vs. expected and vs. zenoh-python |
|---|---|---|
| Intersection and inclusion assertions taken from [RS `tests.rs`] | 122 | 0 |
| Validity `test_case`s taken from [RS `borrowed.rs`] | 22 | 0 |
| Canonization assertions taken from [RS `canon.rs`] | 9 | 0 |
| Differential fuzz: random KEs built from `a`, `*`, `**`, `$*`, `a$*b`, `@a`, …, 1 to 5 chunks, after autocanonize | 20,000 pairs | 0 (both relations, plus canonized strings) |

So a faithful port of the current semantics is a few hundred lines, tests included. That is about the size of one plugin module. The `$*` and `@` rules make up most of the subtle code. Without them (only `*` and `**`) the matcher is much smaller.

### 2.2 Upstream test vectors you can reuse

- `commons/zenoh-keyexpr/src/key_expr/tests.rs`: 64 `intersect` and 58 `includes` assertions, covering `*`, `**`, `$*` and `@`. The fuzz test there (`fuzz()`) only checks that the intersectors agree with each other. It has no ground truth.
- `borrowed.rs`: 22 validity `test_case`s, each mapped to an error code.
- `canon.rs`: 9 canonization assertions, plus 10 inputs that `autocanonize` must reject.
- The RFC examples in §1.6 above.
- The vectors are plain string literals in `assert!(intersect("…", "…"))` form, so a regex can pull them out. That is how the check above was done.
- **Licence of the vectors:** every `zenoh-keyexpr` file has the header `SPDX-License-Identifier: EPL-2.0 OR Apache-2.0` [RS file headers]. GrADyS-SIM NextGen is MIT (`LICENSE.txt`, `pyproject.toml`). Copying the vectors would be under the Apache-2.0 option, which requires keeping the copyright notice and attribution. This is a fact to weigh, not legal advice.

### 2.3 Other properties

- No new dependency. Works anywhere the simulator runs: pure-Python simulation, OMNeT++ integrated mode and real deployment.
- Speed is CPython-level. The reference intersector's worst case is exponential with many `**` and `$*`, and a port has the same worst case. Typical simulator workloads use short KEs, which is fine.
- Maintenance risk: the RFC says more DSLs are planned ("Future plans"). A port would have to follow any change to the semantics by hand. Verbatim chunks (0.11.0) were the last change to matching behaviour [RFC].

---

## 3. Option B: zenoh-python's `KeyExpr` as an optional dependency

### 3.1 What the API offers (1.10.2) [PYI]

`zenoh.KeyExpr(s)` validates strictly and raises `ZError`. The class also has `KeyExpr.autocanonize(s)`, `.intersects(other)`, `.includes(other)`, `.relation_to(other)` (unstable, returns `SetIntersectionLevel`), `.join(other)`, `.concat(other)` and `__str__`. `other` can be a `KeyExpr` or a `str`. **No `Session` is needed**: I tested `KeyExpr` in isolation and it works.

### 3.2 Packaging facts [PYPI]

| Property | Value |
|---|---|
| Distribution name / import name | `eclipse-zenoh` / `zenoh` |
| Latest version | 1.10.2 (2026-10-28). The project releases often: 1.3.0 through 1.10.2 are all on PyPI |
| Licence (classifiers) | Apache Software License **and** EPL-2.0 (the source headers say `EPL-2.0 OR Apache-2.0`) |
| `requires_python` | `>=3.8` (classifiers list 3.8 to 3.12) |
| Wheel ABI | `cp39-abi3`, a single stable-ABI wheel per platform, so CPython 3.9 and later. This covers the project's `requires-python = ">=3.10"`. I confirmed it imports and runs on CPython 3.13.5 |
| Runtime dependencies | None (`requires_dist` is empty) |
| Wheels | Windows `win_amd64` (9.1 MB). Linux `manylinux2014` x86_64, i686 and armv7l, `manylinux_2_28` aarch64, plain `linux_armv6l`. macOS x86_64 and universal2 |
| No wheel for | Windows ARM64, musllinux (Alpine), PyPy-specific builds. On those, pip falls back to the 170 KB sdist, which needs a **Rust toolchain** to build (the package is Rust plus PyO3) |
| Install weight | Wheels are 9 to 19 MB. Installed on Windows: **26 MB**, almost all of it the single native module `zenoh/zenoh.pyd` (25 MB) |
| Import cost | `python -X importtime -c "import zenoh"`: about 4.3 ms cumulative on the test machine |

### 3.3 Other properties

- You get the exact upstream semantics, including future DSLs, by upgrading the package.
- It installs the whole Zenoh runtime (sessions, networking, SHM) even if only `KeyExpr` is used. Zenoh has no smaller wheel that contains only key expressions.
- The project's current mandatory dependencies are `websockets`, `uav-api`, `pandas` and `aiohttp` [`pyproject.toml`]. Adding `eclipse-zenoh` as an optional dependency would mean a `[project.optional-dependencies]` extra, with code that falls back when the import fails.
- In OMNeT++ integrated mode and on real drones, the Python process would need the wheel available on that host. Wheels exist for Raspberry Pi-class ARM (armv6l, armv7l, aarch64).

---

## 4. Side-by-side summary of facts

| | A: pure-Python port | B: `eclipse-zenoh` `KeyExpr` |
|---|---|---|
| Size / weight | About 140 LOC (measured prototype) plus tests | 26 MB installed, 9 to 19 MB wheel |
| New dependency | None | Optional extra, native Rust extension |
| Python versions | Whatever the project supports | CPython ≥3.9 through abi3 |
| Platforms | All | Prebuilt wheels for common platforms. Win-ARM64 and musl need Rust to build from source |
| Matches upstream semantics | 0 differences on 153 upstream vectors and 20k fuzz pairs, but only for **today's** rules | By construction |
| Follows future KE changes | Manual work | Upgrade the package |
| Licence | Code written for the project is MIT. Copied upstream test vectors fall under EPL-2.0 OR Apache-2.0 | Apache-2.0 OR EPL-2.0 |

Both options can coexist: pure Python by default, with the upstream test vectors used as a conformance suite, and an optional differential test against `eclipse-zenoh` when it is installed. That pairing is an observation, not a recommendation.
