# NOTICE

`gettext_po_mo` (`Blood-Libs/gettext-po-mo`) is an independent, clean-room pure Blood
implementation of the GNU gettext **Portable Object (`.po`)** and **Binary Machine Object
(`.mo`)** formats, including zero-allocation streaming `.po` parsing, zero-copy `.mo` lookup
(O(log N) binary search and GNU PJW hash table), canonical `.po` and `.mo` writers, and a
zero-allocation `Plural-Forms` C-expression evaluator.

## Upstream References Studied

- **Project:** `mondeja/rspolib` (crate `rspolib` `0.2.0`)
  - **Repository:** <https://github.com/mondeja/rspolib>
  - **Commit SHA studied:** `1573a8b71403273ffc4b0b69319d0a1d8b57ffdf` (release `0.2.0`)
  - **Original Author:** Álvaro Mondéjar Rubio and contributors
  - **Original License:** MIT License (`Copyright (c) 2023-2025 Álvaro Mondéjar Rubio`)
- **Specification:** GNU gettext Utilities — The Format of PO Files, The Format of GNU MO
  Files, and Plural Forms (`Plural-Forms` C expression grammar & `intl/hash-string.c` PJW hash)
  - **Reference:** <https://www.gnu.org/software/gettext/manual/gettext.html>

## Scope Implemented

- **Core Spans & Diagnostics (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span`, `ByteOrder`, `GettextError`, and `PoHeaderPair`.
  - GNU gettext constants (`MO_MAGIC_LE = 0x950412de`, `MO_MAGIC_BE = 0xde120495`,
    `MO_EOT_BYTE = 0x04`).
- **Escaping & Zero-Allocation Unescaping (`escape.blood`):**
  - Full C / GNU gettext escape sequences: `\n`, `\r`, `\t`, `\\`, `\"`, `\a`, `\b`, `\f`,
    `\v`, `\0`, octal `\NNN` (`0..=255`), and hexadecimal `\xHH` (1–2 hex digits).
  - SIMD-accelerated `PoUnescapeIter`, `unescape_po_into`, `unescape_po_to_slice`
    (`@budget(max_heap_allocs: 0)`), `unescape_po`, `escape_po_into`, and `escape_po`.
- **Portable Object `.po` Parser & Writer (`po.blood`):**
  - Zero-allocation SIMD-accelerated 40-byte `@derive(Copy)` `PoStream` and `PoEntryIter`
    proven under `@budget(max_heap_allocs: 0)`.
  - Full `.po` syntax: UTF-8 BOM, CRLF/LF, header comments, translator comments (`# `),
    extracted comments (`#.`), occurrences (`#: file:line`), flags (`#, fuzzy, c-format`),
    previous values (`#| msgctxt`, `#| msgid`, `#| msgid_plural`, `#| "..."`), obsolete
    entries (`#~ `), `msgctxt`, `msgid`, `msgid_plural`, `msgstr`, `msgstr[0..N]`,
    concatenated multiline strings, and `msgid ""` metadata header parsing.
  - Owned `PoCatalog` / `PoEntry` AST and canonical round-trip `PoWriter` / `write_po`.
- **Binary Machine Object `.mo` Reader & Writer (`mo.blood`):**
  - Little-Endian (`0x950412de`) and Big-Endian (`0xde120495`), revisions `0.0` and `0.1`.
  - 40-byte `@derive(Copy)` `MoView` and 24-byte `@derive(Copy)` `MoEntryView` with strict
    bounds & NUL-terminator validation, O(log N) zero-alloc binary search (`lookup`), and
    O(1) GNU gettext PJW hash table lookup (`lookup_hash`, `pjw_hash`, `pjw_hash_ctx`).
  - Owned `MoCatalog`, bidirectional `.po` <-> `.mo` conversion (`MoCatalog.from_po`,
    `PoCatalog.from_mo`), and canonical LE/BE `MoWriter` with lexicographic key sorting and
    optional prime-sized PJW hash table generation.
- **`Plural-Forms` Evaluator (`plural.blood`):**
  - Zero-allocation recursive-descent parser & evaluator for `nplurals=N; plural=<expr>;`
    covering full C99 operator precedence (`?:`, `||`, `&&`, `==`, `!=`, `<`, `<=`, `>`,
    `>=`, `+`, `-`, `*`, `/`, `%`, `!`, `+`, `-`, `(...)`, `n`, integers), short-circuit
    evaluation, and anti-DoS recursion depth guard (`MAX_PLURAL_DEPTH = 64`).

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
