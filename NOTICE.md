# Notice and Attribution

`Blood-Libs/biblatex` is an independent pure-Blood implementation of a **BibTeX & BibLaTeX parser, macro expander, LaTeX-to-Unicode codec, typed field evaluator (`Person`, EDTF `Date`, `PageRanges`, `Language`), `crossref`/`xdata` resolver, and BibLaTeX / BibTeX / CSL-JSON serializer**, inspired by and validated against the upstream Rust reference implementation:

- **Upstream repository:** `https://github.com/typst/biblatex`
- **Exact commit SHA studied:** `95d822715b606528d0ec22f0c66bbee7ac4a4ee0`
- **Upstream license:** `MIT OR Apache-2.0`
- **Upstream author & contributors:**
  ```text
  Martin Haug <mhaug@live.de> and the Typst / biblatex contributors
  ```

Additional specifications referenced during implementation:
- Oren Patashnik, *BibTeXing* (`btxdoc.pdf`, 1988) & Nicolas Markey, *Tame the BeaST* (BibTeX name splitting and entry grammar).
- Philipp Lehman, Philip Kime, Moritz Wemheuer, *The `biblatex` Package* (`biblatex.pdf`, v3.21) — entry types, field aliases, verbatim fields, extended name format, `crossref`/`xdata` inheritance, and EDTF / ISO-8601 dates.
- Citation Style Language (CSL-JSON) 1.0.2 data item schema for direct Pandoc/Zotero/Typst interoperability.

All `.blood` source code in this repository was written from scratch in pure Blood (`v0.0.26`) with `caps: []`, `deps: []`, and zero `unsafe`, and is distributed under the Apache License, Version 2.0 (see [`LICENSE`](./LICENSE)).
