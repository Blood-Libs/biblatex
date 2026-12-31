# Changelog

All notable changes to `Blood-Libs/biblatex` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Single-Pass Streaming Parser & Fused SIMD `{...}` Lex+Decode (`lexer.blood`, `parser.blood`):**
  - Added `parse_bibliography_direct` streaming straight from UTF-8 bytes into `Bibliography` without building an intermediate `RawBibliography` AST (with automatic fallback to 2-pass `parse_raw` + `bibliography_from_raw` for forward/redefined/late `@string` macros or `>64` macros).
  - Replaced byte-by-byte lexing with a 256-byte `LEX_CLASS` table, zero-alloc span scanners (`lex_ident_span`, `lex_key_span`, `lex_number_span`), SIMD `std.bytes.find_byte2` (`@`/`%`), `std.bytes.find_byte3` (`{`/`}`/`\`), and zero-false-positive SIMD `std.bytes.find_stop_nibble` for `"..."` strings.
  - Added 16-byte SIMD `find_content_stop_{norm,verb}` (`std.simd.u8x16.swizzle` + adjacent-space & adjacent-hyphen `--` detection) fused directly with `{...}` lexing so plain fields (`abstract`, `keywords`, `doi`, `url`, `isbn`, `date`, `year`, `edition`) lex, validate, and decode in a single SIMD pass with zero intermediate buffers.
  - Added zero-recursion ASCII diacritic fast paths in `content_backslash_into` (`\"{o}`, `\'e`, `\c{c}`, `\~{a}`, `\^{e}`, `\v{s}`, etc.) writing directly to the chunk buffer, plus O(1) length-1 fast dispatch in `execute_latex_command`.
  - Pre-allocated `Bibliography.entries`/`keys_index` and `Entry.fields`, replaced duplicate-field scans during parsing with an O(1) `u64` standard-field bitmask (`normalize_field_key_with_bit`), and short-circuited `resolve_all_crossrefs` with zero clones when no entry defines `crossref`/`xdata`.
- **O(1) Key/Type/Month Normalization & Zero-Clone Accessors (`types.blood`, `entry.blood`, `date.blood`):**
  - Replaced linear `eq_ignore_ascii_case` chains in `normalize_field_key`, `EntryType.parse`, `month_for_abbr`, and `month_for_name` with O(1) length + leading-byte / packed `u32` dispatch.
  - Fast-pathed `format_verbatim` (zero per-char UTF-8 decoding via `std.bytes.find_byte2` + bulk `push`), `flatten_chunks` (zero-alloc no-op check), ASCII `is_unicode_{ws,upper,lower}` and `trim_*`, length+byte0-filtered `Entry.find_field_idx`, and borrowed `Entry.require_text` (eliminating `Vec<SpannedChunk>` clones in `doi`, `url`, `isbn`, `issn`, `eprint`, `file`, `abstract_text`).
- **Zero-Intermediate-Alloc Person & Date Fast Paths (`person.blood`, `date.blood`):**
  - Added `parse_person_list_single_normal` parsing 0-, 1-, and 2-comma BibTeX names directly via byte-slice boundaries (no `split_token_lists_with_kw`, no `Vec<ChunkChar>`, no per-char Unicode case calls inside words, single-word surname fast path).
  - Added zero-allocation straight-line `try_parse_iso_date_fast` (`YYYY`/`YYYY-MM`/`YYYY-MM-DD`) and `try_parse_three_fields_fast` (`year` + `month`).

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) BibTeX & BibLaTeX parser, macro expander, LaTeX-to-Unicode codec, typed field evaluator, and serializer with `caps: []`, `deps: []`, `0 unsafe`, compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Byte-Oriented Lexer & Raw Parser (`lexer.blood`, `types.blood`):**
  - Full support for `{...}` and `(...)` entry delimiters, `@string`, `@preamble`, `@comment`, free text outside entries, and `%` line/inline comments.
  - `#`-concatenated values across `{braced}` nesting, `"quoted"` strings allowing `"` inside `{...}`, bare numbers, and bare macro identifiers (`jan`..`dec` + `@string`).
  - Case-insensitive ASCII entry type and field key normalization with zero-allocation static fast paths for common BibTeX/BibLaTeX keys.
  - Structured `ParseError { line, col, byte_offset, span, kind }` with `MAX_DEPTH = 128` nesting guard and UTF-8 validation (`parse_bytes`).
- **LaTeX-to-Unicode & Reverse ASCII Codec (`latex.blood`, `parser.blood`):**
  - 16+ combining/precomposed TeX diacritics (complete Latin-1 / Latin Extended-A / Extended Additional NFC table including dotless `\i` and `\j`), special letters/ligatures (`ß`, `ø`, `ł`, `æ`, `œ`, `Å`, `Đ`, `Ł`, `Œ`, `Æ`, `Ø`), typographic dashes/quotes/NBSP (`--`, `---`, `` `` ``, `''`, `~`), escapes (`\&`, `\%`, `\$`, `\#`, `\_`, `\{`, `\}`), TeX logos (`\LaTeX`, `\TeX`, `\BibTeX`), and formatting command unwrapping (`\emph`, `\textbf`, `\textit`, etc.).
  - `Chunk` model (`Normal`, `Verbatim`, `Math`) preserving case-protection and verbatim field semantics (`url`, `doi`, `file`).
  - `encode_latex_text` and `chunks_to_plain_text` for classic ASCII BibTeX compatibility.
- **Typed Field Evaluators (`person.blood`, `date.blood`, `fields.blood`):**
  - Official BibTeX 3-form `Person` parser (`First von Last`, `von Last, First`, `von Last, Jr, First`), `{Verbatim}` organization protection, `and` / `and others` splitting, and BibLaTeX Extended Name Format.
  - EDTF / ISO-8601 `Date` & `Datetime` parser (`YYYY`, `YYYY-MM`, `YYYY-MM-DD`, timestamps + timezone offsets, closed/open intervals, `X` wildcards, `~`/`?`/`%`, negative/BCE years, leap-year validation) plus legacy `year` + `month` + `day` fallback.
  - `PageRanges`, Roman numerals, `Pagination`, `EditorType`, `Gender`, and 43 BibLaTeX `Language` variants with BCP-47 tags.
- **Bibliography Model, Crossref & Serializers (`entry.blood`, `serialize.blood`):**
  - `Bibliography` backed by HashDoS-safe `std.SecureMap<str, u64>` indexing citation keys and `ids` aliases, plus `preamble` and expanded `strings`.
  - All 33 standard `EntryType` variants + legacy aliases + `Unknown(str)`, 50+ typed accessors, `Entry.verify()`, and cycle-safe `crossref`/`xdata` inheritance.
  - UTF-8 `to_biblatex_string()`, ASCII-escaped `to_bibtex_string()`, and direct streaming RFC 8259 **CSL-JSON 1.0.2** (`to_csl_json()`, `to_csl_json_pretty()`).
- **Test Suite:**
  - 38 unit, integration, upstream fixture (`comments.bib`, `case.bib`, `cross.bib`, `editortypes.bib`, `extended_name_format.bib`, `rass.bib`, `gral.bib`, `libra.bib`, `incorrect_syntax.bib`, `incorrect_data.bib`), CSL-JSON `std.json.decode`, and `std.Tape` property/fuzz tests.
