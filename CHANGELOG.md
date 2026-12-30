# Changelog

All notable changes to `Blood-Libs/biblatex` are documented in this file.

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
