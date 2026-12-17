# apertium-shy

Monolingual Apertium morphological transducer and constraint grammar skeleton for **Shawiya / Tachawit** (`shy`, `shy_Latn`).

- **Tagset**: aligned with `amazigh-tagset-v1.md` (verbs & clitics `<pers><nb><genre>`, nouns `<genre><nb><état>`, `<pret_neg>` vs `<neg>`).
- **Script**: Latin (`shy_Latn`, UTF-8 NFC). Optional Neo-Tifinagh (`shy_Tfng`) via a separate `Latn <-> Tfng` transducer.
- **License**: GPL-3.0-or-later.
- **Status**: Initial compilable skeleton (ready for verified corpus-backed entries).

## Build

./autogen.sh
make
