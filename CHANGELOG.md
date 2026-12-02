# Changelog

All notable changes to lsm-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.3 — 2026-12-02

### Changed

- Internal: `lsmsst.block_for` calls `list.lower_bound_by` in place of a hand-written loop. The separators are sorted, so the answer is that of the loop. No public signature and no answer changed.

This release requires novo 0.26.10 or later.

## 0.1.2 — 2026-12-02

### Changed

- The dependency range of crc-nv is `^0.2.0`.  `lsmsst.block_crc()` and `lsmwal.record_crc()` answer `crc.crc32c()`, which crc-nv 0.2.0 keeps.  The type `crc.Crc` of their answers gains a field in crc-nv 0.2.0 and is built by the constructors only, so no signature of this package and no answer changes.

### Added

- `tests/lsmcrc_tests.nv`, one case: the block checksum and the record checksum of `123456789` are 0xE3069283, the check value of CRC-32C, whole and folded a byte at a time through `lsmwal.fold_checksum`, and a chain split in two continues where it stopped.

## 0.1.1 — 2026-11-29

### Changed

- Internal: the little-endian 32-bit reads of `lsmsst` and `lsmwal` call `bytes.read_u32_le`, and `keys_eq` is `a == b`. No public signature and no answer changed.

This release requires novo 0.26.3 or later.

## 0.1.0 — 2026-11-03

### Fixed

- A table block whose entry declares a key longer than the key limit, or a key or payload length that cannot fit in the block, is refused instead of overflowing the length sum.

### Changed

- The merge, compaction-planning and table-check internals hold "no source", "no level" and "no earlier offset" as optionals instead of `-1`; no public signature or result changes.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-11

Every body under `src/` is written, so the package is a merge tree
rather than a description of one.  `stability` moves from `draft` to
`"experimental"`, the manifest floor is novo 0.20.2, the description
loses its interface-only tail, and the five suite headers lose their
red-on-purpose note.

### Added

- `tests/lsm_edge_tests.nv` — 20 tests over inputs no writer produces
  and no caller can ask for: a negative length that arrives as a fault
  rather than a length, a block whose restart array points outside it,
  a footer and an index built by hand, a damaged log header and a torn
  record, a batch that runs out halfway, an entry after the block that
  held it closed, and a value one byte over the limit.
- `lsmsst.LsmWriter` carries `block_at` and `last_seq`: where the open
  block starts, and the sequence of the entry added last, which is what
  refuses a second version of one key at a sequence that is not lower.
- `lsmmerge.LsmMerge` carries `last_seq`, `emitted_count` and
  `dropped_count`: the sequence the last emitted entry carried, and the
  two totals a compaction reports without walking its own output.

### Changed

- **One assertion in `lsmmem_tests` was unsatisfiable and is
  repaired.**  `separator("applic", "apply")` answers `"applj"`, five
  bytes, and the case compared that against the *second* key — also
  five bytes — so it asked whether 5 < 5.  The case's own name is "it
  is shorter than the longer of them", and `"applic"` is the longer at
  six bytes, so the assertion now names the first key.  The bytes it
  runs on are unchanged, as is every other assertion in the case.  The
  comment above the fixture named `"application"` where the fixture
  holds its first six bytes, and now names the bytes that are there.
  The name settled which side was wrong, which is the test that
  separates this from a judgement call — the fourth edit of its kind in
  this directory, recorded in `ORACLE-EDITS.md` class 1.
- **Twenty-nine `== false` comparisons across the five suites are
  spelled `not`.**  The 0.20.2 linter raises `redundant-bool` on each
  and suggests exactly that rewrite, which is the same predicate.  All
  twenty-nine are pre-existing — `lsmmem` 8, `lsmwal` 8, `lsmlevel` 6,
  `lsmmerge` 5 and `lsmsst` 2, the same counts at the same lines at
  `HEAD` — and no assertion's meaning changed.

### Known

- Seventeen lines under `src/` are arms no input reaches, each with a
  `cov: skip` marker naming its reason: a clamp for an options value no
  caller builds, a bounds check the caller already made, an error arm
  on a function with no failure path, and the merge's two indices that
  cannot be outside its sources.
- `lsmmem.get` reads the memtable's entry list through its own field
  on every step rather than through a `let`-bound name.  A shape that
  bound the list and answered an element of the binding answered a
  corrupted entry on a later call, and it is filed against the
  toolchain with both probes and the A/B comparison that showed it.
  Restoring the binding on novo 0.20.2 reproduced nothing — the probes
  and every suite answer the same either way — and the filing says so.

## 0.0.3 — 2026-09-25

The package builds with novo 0.11.  Every body is still `todo()`.

- The lock file moves crc-nv 0.1.4 to 0.1.5, leb128-nv 0.1.5 to 0.1.7,
  varint-nv 0.1.4 to 0.1.6 and zigzag-nv 0.1.4 to 0.1.5.  leb128-nv
  0.1.5 and varint-nv 0.1.4 write into lists through names that are not
  declared `var`, which novo 0.11 refuses (E2038), so this package did
  not build with novo 0.11 against them.  No requirement in the manifest
  changed.

## 0.0.2 — 2026-09-15

- README rewritten to the package README style guide (docs/writing-a-readme.md).
- `LsmFault` now declares the `impl Error` its own `Result` positions
  require.  `Result<T, E>` has carried the bound `E: Error` since SPEC
  § 3.4, and the compiler enforced it only when `E` was declared in the
  module that named it — so `Result<_, lsmerror.LsmFault>` was accepted
  across modules with no impl anywhere.  The impl is the signature this
  package always meant; nothing else about the interface changed.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `lsmmem` — `LsmEntry` with a sequence and a kind, `compare_entries`
  (the package's one comparator), the memtable as a sorted value,
  `LsmRange` inclusive at both ends, and `separator` / `prefix_end`,
  the two key computations an index and a prefix scan need.
- `lsmsst` — the LevelDB table format: a writer that refuses an
  out-of-order entry, a reader that answers `LsmNeedBytes` instead of
  reading, block and range lookups, and `bloom_says_absent`, whose
  name says which way the asymmetry goes.
- `lsmwal` — a header with salts, records with a cumulative checksum
  and the commit marker inside them, and a recovery that stops at a
  torn tail and keeps everything committed before it.
- `lsmlevel` — the manifest, `read_path`, the level budgets, and
  `pick`, which answers a plan and runs nothing.
- `lsmmerge` — a fed merge over sources in precedence order, with
  `would_drop` published so the invisible decision is testable.
- `lsmerror` — faults that name a block rather than a file, and
  `ends_recovery`, which separates a torn log from a corrupt one.

### Known

- **The order is by key ascending, then by sequence DESCENDING**, and
  it is one public function because every LSM correctness bug is that
  comparator applied inconsistently somewhere.
- **A tombstone may only be dropped at the bottom level**, and the
  decision is `lsmlevel.plan_may_drop_tombstones`, passed to
  `lsmmerge.merge` as an argument so the merge cannot decide it.
- **The reader asks and the caller performs**, in byte ranges rather
  than pages — deliberately a different type from btree-nv's
  `PageRequest`, because a page and a range are different shapes.
- **The merge is fed, not pulling**: a pulling iterator would need a
  trait with an effect row, which a `core` function cannot call and
  stay inside its budget.
- **A torn tail and a stale generation end recovery and are not
  corruption**; `ends_recovery` exists so treating them as corruption —
  and losing every committed write in the log — cannot be written by
  accident.
- **Level 0 overlaps and every other level does not**, so its trigger
  is a table count and theirs is bytes; `is_overlapping` is the
  predicate and `read_path` answers the consult order.
- **A compaction planner answers a plan and runs nothing**, which is
  what makes a policy testable without a file, a thread or a clock.
- **The WAL shape is pager-nv's and the dependency is not**: pager-nv
  is `host`, so the three decisions are named in `lsmwal`'s module
  comment rather than imported.
- **Two `core` dependencies**, crc-nv and varint-nv.
- **No device claim**: a memtable is heap byte strings and a bloom
  filter is more memory than a microcontroller has.
