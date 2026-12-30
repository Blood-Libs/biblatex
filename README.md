# `biblatex` — Pure Blood BibTeX & BibLaTeX Parser, Macro Expander, LaTeX Codec & CSL-JSON Exporter

Pure Blood (`v0.0.26`) library for parsing, evaluating, validating, and serializing **BibTeX** and **BibLaTeX** bibliographies, with **`caps: []`**, **`deps: []`**, **0 `unsafe`**, and full compatibility with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.

Inspired by and validated against [`typst/biblatex`](https://github.com/typst/biblatex) (`95d822715b606528d0ec22f0c66bbee7ac4a4ee0`).

## Installation

```sh
blood pkg add github:Blood-Libs/biblatex@v0.1.0
```

## Quick Start

```blood
namespace example

pub fn demo() fails { biblatex.ParseError, biblatex.RetrievalError } {
    let src: str = r#"
@string{JRN = "Journal of Computer Science"}
@article{silva2026,
  author = {Jo\~{a}o da Silva and M\"{u}ller, S\o{}ren},
  title = {Fast {BibTeX} Parsing with $\mathcal{O}(n)$ Scanning},
  journaltitle = JRN,
  date = {2026-04-15},
  volume = {12},
  pages = {10--25, 30},
  doi = {10.1000/jcs.2026.01},
}
"#
    let bib: biblatex.Bibliography = biblatex.Bibliography.parse(src)?
    let entry: view biblatex.Entry = bib.get("silva2026") ?? biblatex.Entry.new("", .Misc)

    let authors: biblatex.PersonList = entry.author()?
    // authors.people[0]: given_name = "João", prefix = "da", name = "Silva"
    // authors.people[1]: given_name = "Søren", name = "Müller"

    let sentence: str = entry.get_sentence("title") ?? ""
    // "Fast BibTeX parsing with $\mathcal{O}(n)$ scanning"

    let bibtex_ascii: str = bib.to_bibtex_string()   // ASCII + LaTeX escapes
    let csl_json: str = bib.to_csl_json_pretty()     // Pandoc / Zotero / Typst CSL-JSON
    let _ = (authors, sentence, bibtex_ascii, csl_json)
}
```

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `types.blood` | `Span`, `TokenKind`, `ParseError`/`ParseErrorKind`, `TypeError`/`TypeErrorKind`, `RetrievalError`, `Chunk` (`Normal`/`Verbatim`/`Math`), `SpannedChunk`, `EntryType` (all 33 BibLaTeX/BibTeX types + aliases + `Unknown`), `Requirements`, `Report`, `Permissive<T>`, `Pagination`, `EditorType`, `Gender`, `Language` (43 languages + BCP-47), chunk formatting/splitting helpers |
| `lexer.blood` | Zero-copy byte-oriented lexer over `[u8]` (`parse_raw`, `parse_raw_bytes`, `parse_raw_with_depth`): `{...}` and `(...)` delimiters, `@string`, `@preamble`, `@comment`, inline/outside `%` comments, free text skipping, `#` concatenation, quotes with nested `{...}` containing `"`, bare numbers, `MAX_DEPTH = 128`, UTF-8 BOM & validation |
| `latex.blood` | Complete LaTeX-to-Unicode decoder (16+ combining/precomposed diacritics including dotless `\i`/`\j`, special letters/ligatures, typographic symbols, formatting commands `\emph`/`\textbf`/`\textit`/etc.) and ASCII reverse encoder (`encode_latex_text`, `escape_biblatex_text`) |
| `parser.blood` | Content chunk parser (`Normal`/`Verbatim`/`Math`), typographic ligatures (`--`, `---`, `` `` ``, `''`, `~` -> NBSP) disabled in verbatim fields (`url`, `doi`, `file`), `@string` + `jan`..`dec` macro expansion with cycle protection, `parse_bibliography`, `parse_bibliography_bytes`, `decode_latex` |
| `person.blood` | Official BibTeX 3-form name splitter (`First von Last`, `von Last, First`, `von Last, Jr, First`), `{Verbatim}` organization protection, `and` + `and others` splitting, BibLaTeX Extended Name Format (`given=`, `family=`, `prefix=`, `suffix=`, `id=`, `prefix-i=`, `given-i=`, `useprefix=`), `format_person`, `format_person_bibtex`, `person_list_to_chunks` |
| `date.blood` | EDTF / ISO-8601 `Date` & `Datetime` parser (`YYYY`, `YYYY-MM`, `YYYY-MM-DD`, timestamps + timezone offsets, intervals `2020/2026`, open bounds `2020/` & `/2026`, `X` ranges `19XX`, `~`/`?`/`%`, BCE/negative years `-0044`, leap-year validation) and legacy `year`/`month`/`day` (`jan`..`dec`, full names, embedded days, `AD`/`CE`/`BC`/`BCE`) |
| `fields.blood` | `PageRange`, `PageRanges` (`10--25, 30, 42-48`, Unicode en/em-dash), `parse_i64` + Roman numerals (`I`..`MMMCMXCIX`), comma/keyword lists, `Pagination`, `EditorType`, `Gender`, `Language` |
| `entry.blood` | `Entry` with 50+ typed getters/setters and `Entry.verify()`, `Bibliography` with HashDoS-safe `std.SecureMap<str, u64>` key & alias indexing (`ids`, `alias`, `insert`, `remove`), and recursive `crossref`/`xdata` inheritance with cycle detection |
| `serialize.blood` | UTF-8 `to_biblatex_string`, ASCII-escaped `to_bibtex_string` (expanding `date` -> `year`/`month`/`day` and mapping BibLaTeX -> BibTeX types/fields), and direct streaming RFC 8259 **CSL-JSON 1.0.2** export (`to_csl_json`, `to_csl_json_pretty`) via `std.json.Writer` |

> **Note on `Datetime` numbering:** Unlike `typst/biblatex` (which uses 0-indexed months/days), `biblatex.Datetime` uses standard **1-based** `month` (`1..=12`) and `day` (`1..=31`), matching ISO-8601 and CSL-JSON directly. Astronomical year numbering is used (`2026` = 2026 CE, `0` = 1 BCE, `-44` = 45 BCE / `-0044`).

## Feature Parity vs Upstream (`typst/biblatex`)

| Feature | Status | Notes |
|---|---|---|
| BibTeX & BibLaTeX lexer (`{...}` and `(...)` entries) | **Full+** | Adds `(...)` entry delimiters, `"` inside `{...}` in quoted strings, `MAX_DEPTH = 128`, 1-based `line`/`col` diagnostics |
| `@string`, `#` concatenation, `@preamble`, `@comment` | **Full+** | Case-insensitive `@string` lookup, macro cycle detection, `#`-concatenated `@preamble`, `Bibliography.preamble` & `Bibliography.strings` |
| Built-in month macros (`jan`..`dec`, `june`, `july`, `sept`) | **Full** | Overridable by explicit `@string` definitions |
| `Chunk` model (`Normal`, `Verbatim`, `Math`) | **Full** | Exact case-protection (`format_sentence`, `format_verbatim`, `chunks_to_plain_text`) |
| All 33 standard `EntryType` variants + aliases + `Unknown` | **Full** | `conference` -> `InProceedings`, `electronic`/`www` -> `Online` |
| LaTeX-to-Unicode diacritics, ligatures & symbols | **Full+** | 16+ diacritics with full Latin NFC table, `\i`/`\j`, `` `` ``/`''`/`~` NBSP, formatting commands (`\emph`, `\textbf`, `\textit`, etc.) |
| Reverse ASCII LaTeX encoder (`encode_latex_text`) | **Added** | Produces pure ASCII BibTeX output that roundtrips back to Unicode |
| `Person` (3 BibTeX forms + Extended Name Format + `and others`) | **Full** | Case- and verbatim-aware splitting, institutional `{...}` protection |
| EDTF / ISO-8601 `Date` & legacy `year`/`month`/`day` | **Full** | Ranges, open ranges, `X` wildcards, `~`/`?`/`%`, BCE/AD, timestamps + TZ offsets, leap-year checks |
| `PageRanges`, Roman numerals, `Pagination`, `EditorType`, `Gender`, `Language` | **Full** | 43 BibLaTeX languages with built-in BCP-47 tags |
| `crossref` & `xdata` inheritance + `ids` aliases | **Full** | Multi-hop `xdata`, `Periodical`/`Collection`/`Mv*` field remapping, cycle detection |
| `Entry.verify()` validation report | **Full** | Reports `missing`, `superfluous`, and `malformed` fields |
| `to_biblatex_string` & `to_bibtex_string` | **Full** | Deterministic sorted fields; BibTeX expands `date` and ASCII-escapes Unicode |
| CSL-JSON 1.0.2 export (`to_csl_json` / `to_csl_json_pretty`) | **Added** | Direct streaming export via `std.json.Writer` for Pandoc / Zotero / Typst |

## Known Limitations

- Custom LaTeX macro definitions inside `@preamble` (e.g. `\newcommand`) are preserved verbatim in `Bibliography.preamble` rather than executed by a TeX macro engine.
- Non-standard LaTeX commands without built-in Unicode mappings are preserved verbatim as `\cmd{arg}` / `\cmd `, matching `typst/biblatex`.
- `Bibliography.new()` uses a deterministic pure `SipKey` so the library stays `caps: []`; callers handling untrusted inputs with host entropy can supply a random key via `Bibliography.with_sip_key(key)`.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Attribution

Distributed under the **Apache License, Version 2.0** (see [`LICENSE`](./LICENSE)).
See [`NOTICE.md`](./NOTICE.md) for upstream `typst/biblatex` attribution and specification references.
