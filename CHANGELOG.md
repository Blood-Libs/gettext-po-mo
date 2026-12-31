# Changelog

All notable changes to `gettext_po_mo` (`Blood-Libs/gettext-po-mo`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core Primitives & Diagnostics (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span`, `ByteOrder`, and 22-variant `GettextError` with
    line/offset diagnostics, GNU `.mo` magic constants (`0x950412de` / `0xde120495`), and
    zero-allocation byte/endian helpers.
- **C String Escaping & Zero-Allocation Unescaping (`escape.blood`):**
  - Full GNU gettext / C escape sequences (`\n`, `\r`, `\t`, `\\`, `\"`, `\a`, `\b`, `\f`,
    `\v`, `\0`, octal `\NNN`, hex `\xHH`) with SIMD `std.bytes.find_byte` fast path in
    `PoUnescapeIter`, `unescape_po_into`, `unescape_po_to_slice`, and `escape_po_into`.
- **GNU gettext `.po` Codec (`po.blood`):**
  - 40-byte `@derive(Copy)` zero-allocation streaming `PoStream` and `PoEntryIter` proven
    under `@budget(max_heap_allocs: 0)`.
  - Full `.po` parsing (`parse_po`, `parse_po_bytes`) covering UTF-8 BOM, CRLF/LF, header
    comments, translator (`# `), extracted (`#.`), occurrences (`#: file:line`), flags
    (`#, ...`), previous values (`#| ...`), obsolete entries (`#~ `), `msgctxt`, `msgid`,
    `msgid_plural`, `msgstr`, `msgstr[0..N]`, multiline concatenation, and `msgid ""`
    metadata headers.
  - Canonical round-trip `PoWriter` and `write_po`.
- **GNU gettext `.mo` Binary Codec (`mo.blood`):**
  - 40-byte `@derive(Copy)` `MoView` and 24-byte `MoEntryView` with strict bounds and
    NUL-terminator checks across LE (`0x950412de`) and BE (`0xde120495`), versions `0.0`
    and `0.1`, O(log N) zero-alloc binary search (`lookup`), and O(1) GNU PJW hash table
    lookup (`lookup_hash`, `pjw_hash`, `pjw_hash_ctx`).
  - Owned `MoCatalog`, bidirectional `.po` <-> `.mo` conversion, and canonical LE/BE
    `MoWriter` with lexicographic sorting and prime-sized PJW hash table emission.
- **Zero-Allocation `Plural-Forms` Evaluator (`plural.blood`):**
  - Recursive-descent parser and evaluator for `nplurals=N; plural=<expr>;` supporting all
    GNU gettext C operators, short-circuit branching, and depth limiting (`MAX_PLURAL_DEPTH = 64`).
- **Verification Suite (`po_tests.blood`, `mo_tests.blood`, `plural_tests.blood`):**
  - 37 BIR VM tests covering `.po` & `.mo` round-trips, LE/BE + PJW hash collisions,
    world-language `Plural-Forms` (EN/PT-BR/FR/RU/PL/AR/JA/CS/SL/LT/GA), `@budget(max_heap_allocs: 0)`
    proofs, `std.Tape` property tests, and zero-trap adversarial fuzzing.
