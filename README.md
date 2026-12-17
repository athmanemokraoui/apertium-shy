# apertium-shy

Apertium monolingual morphological transducer and Constraint Grammar package for **Shawiya / Tachawit** (`shy`, `shy_Latn`).

The package is designed for rule-based morphological analysis and generation. Lexical additions require an attested source, explicit provenance, and regression tests.

## Status

This repository is an initial compilable skeleton. It is ready for verified corpus-backed entries, but no corpus source is imported automatically.

The package follows the current Amazigh tagset design. The present codebase uses the tag conventions documented in [`amazigh-tagset-v1`](https://github.com/kabyle-specs/kabyle-specs.github.io/blob/main/specs/amazigh-tagset-v1.md). The full canonical tag migration is planned for a future major version.

## Language and script

- Language: Shawiya / Tachawit
- ISO 639-3 code: `shy`
- Default variety: `shy_Latn`
- Script: Latin
- Encoding: UTF-8 with NFC-normalized text
- Optional Neo-Tifinagh support: `shy_Tfng`, implemented through a separate Latin–Tifinagh transducer

## Verified source policy

The package uses several sources with different roles.

[Tatoeba Tachawit](https://tatoeba.org/en/sentences/show_all_in/shy/none/none/indifferent) currently contains approximately 724 sentences. It is used for coverage analysis, candidate discovery, and evaluation. Its sentences are collaborative data, so each processed item must retain its Tatoeba sentence ID, language code, contributor, translation links, reliability status, and license information.

The [CNRS Pangloss Amoucha Shawiya corpus](https://pangloss.cnrs.fr/corpus/Chaoui_des_Amouchas?lang=en&mode=normal) provides specialist recordings collected by Massinissa Garaoun. The resource describes the speakers as Shawiya and places the variety in the Amoucha area between the Sétif Highlands and the southern Babors. It is a small regional source and must retain its recording and dialect metadata.

The [Shawiya Wiktionary project](https://shy.wiktionary.org/wiki/Main_Page) and its [Wikimedia dumps](https://dumps.wikimedia.org/other/mediawiki_content_current/shywiktionary/) provide lexical candidates. Entries must be extracted with their page title, `shy` language section, part of speech, definitions, citations, revision metadata, and attribution. Wiktionary entries are reviewed candidates rather than automatic grammatical analyses.

A substantial dedicated Shawiya Wikipedia corpus has not been confirmed. General Wikipedia pages are background resources only.

No source is imported directly into the lexicon. Every accepted entry must be reviewed, normalized to the project orthography, assigned an analysis and generation behavior, and covered by regression tests.

## Build

Install the Apertium, HFST, CG3, lexd, and GNU Autotools dependencies required by the package. Then run:

```bash
./autogen.sh
make
```

## Testing

Run the package tests with:

```bash
make test
```

When adding a lexical entry or morphological rule, test both analysis and generation. Add positive regression tests for accepted forms and negative tests for forms that must not be generated.

## Development rules

- Preserve UTF-8 NFC normalization.
- Keep source variety and provenance with every corpus-derived candidate.
- Do not add an unknown corpus form solely because it occurs once.
- Prefer explicit paradigms and rule-based analyses over corpus-specific exceptions.
- Keep internal lexd classes separate from public Apertium tags.
- Add regression tests with every accepted lexical or morphological change.

## License

GPL-3.0-or-later. See [`COPYING`](COPYING).
