# `gettext_po_mo` — Pure Blood GNU gettext `.po` & `.mo` Codec + `Plural-Forms` Evaluator

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/gettext-po-mo/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/gettext-po-mo/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/gettext-po-mo@v0.1.0 --name gettext_po_mo`
> **Docs & Benchmarks:** [blood-libs.github.io/gettext-po-mo/](https://blood-libs.github.io/gettext-po-mo/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.288 ms | 1.898 ms | **Blood 6.59× faster** |
| WASM32 `Oz` gz | 11.1 KiB | 37.4 KiB | -70% |
| Native ELF / RSS | 176.7 KiB / 1912 KiB | 389.3 KiB / 3320 KiB | -55% ELF |
| LLVM Tests | 37/37 passed (0.92s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation streaming and full catalog toolkit for **GNU gettext Portable
Object (`.po`)** and **Binary Machine Object (`.mo`)** files in pure **Blood `v0.0.26`**,
modeled after [`mondeja/rspolib`](https://github.com/mondeja/rspolib) (`0.2.0`, MIT) and the
official GNU gettext specification, extended with a zero-allocation `Plural-Forms` C-expression
evaluator, O(log N) binary search, and GNU PJW hash table generation & lookup.

## Capabilities & Scope

- **Zero-Allocation Streaming `.po` Parser (`po.blood`, `escape.blood`):**
  - 40-byte `@derive(Copy)` `PoStream` and `PoEntryIter` over `[u8]`, proven under
    `@budget(max_heap_allocs: 0)` with SIMD `std.bytes.find_byte` / `find_byte2` line,
    quote, and escape scanning.
  - Full GNU gettext `.po` grammar: UTF-8 BOM, CRLF/LF, header comments, translator
    comments (`# `), extracted comments (`#.`), occurrences (`#: file:line`), flags
    (`#, fuzzy, c-format, python-format`), previous values (`#| msgctxt`, `#| msgid`,
    `#| msgid_plural`, `#| "..."`), obsolete entries (`#~ `), `msgctxt`, `msgid`,
    `msgid_plural`, `msgstr`, `msgstr[0..N]`, multiline string concatenation, and `msgid ""`
    metadata header parsing.
  - Complete C escape sequences (`\n`, `\r`, `\t`, `\\`, `\"`, `\a`, `\b`, `\f`, `\v`, `\0`,
    octal `\NNN`, hex `\xHH`) via zero-alloc `PoUnescapeIter`, `unescape_po_into`, and
    `unescape_po_to_slice`.
  - Owned `PoCatalog` / `PoEntry` AST (`parse_po`, `parse_po_bytes`) and canonical
    round-trip `PoWriter` / `write_po`.
- **Zero-Copy Binary `.mo` Reader & Canonical Writer (`mo.blood`):**
  - Little-Endian (`0x950412de`) and Big-Endian (`0xde120495`), revisions `0.0` and `0.1`.
  - 40-byte `@derive(Copy)` `MoView` and 24-byte `MoEntryView` with strict offset/length
    bounds and trailing NUL validation (`@budget(max_heap_allocs: 0)`).
  - O(log N) zero-alloc binary search (`MoView.lookup`, `lookup_str`, `lookup_ctx_str`),
    handling `msgctxt\x04msgid` and `msgid\x00msgid_plural` without heap allocation.
  - GNU gettext `intl/hash-string.c` compatible PJW 32-bit hash (`pjw_hash`, `pjw_hash_ctx`)
    and O(1) amortized double-hashing `MoView.lookup_hash` (automatic fallback to binary
    search when no hash table is embedded).
  - Canonical `MoWriter` / `write_mo` / `po_to_mo` emitting lexicographically sorted keys,
    LE or BE byte order, optional prime-sized PJW hash table, and exact `.po` <-> `.mo`
    round-trip conversion (`MoCatalog.from_po`, `PoCatalog.from_mo`).
- **Zero-Allocation `Plural-Forms` Evaluator (`plural.blood`):**
  - `parse_plural_forms_header`, `eval_plural_expr`, `eval_plural_forms` (`@budget(max_heap_allocs: 0)`).
  - Full C99 operator precedence (`?:`, `||`, `&&`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `+`,
    `-`, `*`, `/`, `%`, unary `!`/`+`/`-`, `(...)`, integer literals, `n`), short-circuit
    evaluation, and bounded recursion depth (`MAX_PLURAL_DEPTH = 64`).

## Installation

Add `gettext_po_mo` to your `package.blood`:

```blood
Package {
    name: "my_i18n_app"
    src: "."
    deps: [
        Dep { name: "gettext_po_mo", git: "https://github.com/Blood-Libs/gettext-po-mo", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing `.po`, Compiling to `.mo`, and Zero-Alloc Lookup

```blood
let po_src: str = "msgid \"\"\nmsgstr \"\"\n\"Language: pt_BR\\n\"\n\"Plural-Forms: nplurals=2; plural=(n > 1);\\n\"\n\nmsgctxt \"menu\"\nmsgid \"Open\"\nmsgstr \"Abrir\"\n\nmsgid \"%d file\"\nmsgid_plural \"%d files\"\nmsgstr[0] \"%d arquivo\"\nmsgstr[1] \"%d arquivos\"\n"

let cat: gettext_po_mo.PoCatalog = gettext_po_mo.parse_po(po_src)?
let mo_bytes: Vec<u8> = cat.to_mo_bytes(.LittleEndian, true)
let raw: [u8] = mo_bytes.view_of()

// Zero-copy, zero-allocation .mo lookup (both O(log N) binary search and O(1) PJW hash):
let view: gettext_po_mo.MoView = gettext_po_mo.MoView.parse(raw)?
if view.lookup_ctx_str(raw, "menu", "Open") is .Some(entry) {
    let translated: [u8] = entry.raw_trans().slice(raw) // "Abrir"
    let _ = translated
}
```

### Zero-Allocation `Plural-Forms` Evaluation

```blood
let ru_header: [u8] = "nplurals=3; plural=(n%10==1 && n%100!=11 ? 0 : n%10>=2 && n%10<=4 && (n%100<12 || n%100>14) ? 1 : 2);"
let pf: gettext_po_mo.PluralForms = gettext_po_mo.parse_plural_forms_header(ru_header)?
let form_21: u64 = pf.eval(ru_header, 21u64)? // 0
let form_22: u64 = pf.eval(ru_header, 22u64)? // 1
let form_11: u64 = pf.eval(ru_header, 11u64)? // 2
```

### Zero-Allocation `.po` Streaming (`@budget(max_heap_allocs: 0)`)

```blood
let iter: gettext_po_mo.PoEntryIter = gettext_po_mo.PoEntryIter.new(po_bytes)
loop {
    let .Some(entry) = iter.next(po_bytes)? else { break }
    let _ = (entry.start_line, entry.is_plural, entry.obsolete, entry.first_msgid.slice(po_bytes))
}
```

## Coverage & Parity Matrix (vs `rspolib 0.2.0` & GNU gettext)

| Area | Feature | Status | Notes |
|---|---|---|---|
| `.po` Lexer/Stream | `PoStream` & `PoEntryIter` (`@derive(Copy)`, SIMD scan) | Complete | Proven `@budget(max_heap_allocs: 0)` |
| `.po` Comments & Meta | `# `, `#.`, `#:`, `#,`, `#|`, `#~`, BOM, `msgid ""` metadata | Complete | Full parity with `rspolib 0.2.0` & GNU gettext |
| `.po` Escaping | `\n`, `\r`, `\t`, `\\`, `\"`, `\a`, `\b`, `\f`, `\v`, `\0`, `\NNN`, `\xHH` | Complete | Fixes `\v` (`0x0B`) & `\f` (`0x0C`) vs `rspolib 0.2.0` (`\u{11}`/`\u{12}`) |
| `.po` Writer | `PoWriter` / `write_po` canonical multiline & escape emission | Complete | Exact round-trip `parse_po(write_po(cat)) == cat` |
| `.mo` Reader | `MoView` LE (`0x950412de`) & BE (`0xde120495`), rev `0.0`/`0.1` | Complete | Zero-copy, strict bounds & NUL checks; correct `msgctxt\x04msgid` order (fixes `rspolib 0.2.0` `moparser.rs:54` swap) |
| `.mo` Lookup | O(log N) `lookup` + O(1) GNU PJW `lookup_hash` | Complete | Extends beyond `rspolib 0.2.0`, proven `@budget(max_heap_allocs: 0)` |
| `.mo` Writer | `MoWriter` / `write_mo` / `po_to_mo` LE & BE + PJW hash table | Complete | Lexicographically sorted, prime-sized PJW table optional |
| `Plural-Forms` | `parse_plural_forms_header` & `eval_plural_expr` / `eval_plural_forms` | Complete | Extends beyond `rspolib 0.2.0`; full C99 precedence, 0-alloc |
| `.mo` Revision `0.1` Sysdep | System-dependent `PRI*` macro segments (`n_sysdep_segments`) | Phase 2 | Revision `0.1` header accepted; static string tables decoded cleanly |
| Non-UTF-8 Charsets | Legacy ISO-8859-* / KOI8-R `.po`/`.mo` transcoding | Phase 2 | UTF-8 validated strictly via SIMD `std.bytes.validate_utf8` |

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rspolib` 0.2.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`14494318208196711527`), ABBA interleaving, and `5×` liveness gates. Full harness and all 228 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 227-gettext-po-mo Benchmark Workload (GNU gettext `.po` & Binary `.mo` Dual-Format Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.288 ms/call | 1.898 ms/call | **Blood 6.59× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1912 KiB | 3320 KiB | -42% |
| **Native ELF binary** (stripped release) | 176.7 KiB | 389.3 KiB | -55% |
| **Release build time** (cold) | 2.5s | 6.6s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.379 ms/call | 3.457 ms/call | **Blood 9.11× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 39.2 KiB / **13.1 KiB** | 114.0 KiB / 42.9 KiB | -69% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 26.0 KiB / **11.1 KiB** | 86.5 KiB / 37.4 KiB | -70% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0` (0.92s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 6.59× faster natively** (`0.288 ms` vs `1.898 ms`) and **Blood is 9.11× faster in WASM32** (-70% `Oz` gz), with `0 unsafe`, `caps: []`, -55% native ELF, and -42% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
