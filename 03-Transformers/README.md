# Neuroverkot: Transformer-mallit (tekstigeneraattori ja puheentunnistus)

Kaksi osaa, joissa tutustutaan transformer-arkkitehtuuriin. Raportti on tiedostossa [Raportti.md](Raportti.md) ja tehtävänanto tiedostossa `Tehtava3.txt`.

## Osa 1: tekstigeneraattori alusta alkaen (`Tekstigeneraattori.ipynb`)

Pieni decoder-only-transformer (Keras, kurssin Kalevala-pohja), joka on koulutettu Arthur Conan Doylen teokseen *The Adventures of Sherlock Holmes* (Project Gutenberg #1661, tekijänoikeusvapaa). Tokenisointi on SentencePiece BPE.

- 11 malliversiota (koko, kerrokset, attention-päät, sekvenssin ja sanaston pituus), 8 epookkia kukin. Tulokset: `osa1_tulokset.csv`.
- Suurin malli (3,1 M parametria) paransi perplexityä 156:sta 81:een, mutta koulutus kesti 8,7 kertaa pidempään kuin pienimmällä.
- Generoitua tekstiä analysoitiin eri lämpötiloilla (0,2–1,5).

## Osa 2: puheentunnistus Whisperillä (`Puheentunnistus.ipynb`)

Esikoulutetut Whisper-mallit (tiny, base, small) ryhmän omilla ääninäytteillä (`voices/`, käsikirjoitus `voices/Kasikirjoitus.md`).

| Malli | WER (ka) | CER (ka) |
|---|---:|---:|
| tiny | 0,51 | 0,14 |
| base | 0,41 | 0,09 |
| small | **0,21** | **0,06** |

Lisäksi kokeiltiin kohinan sietoa (SNR 20 … −5 dB), kielentunnistusta ja mel-spektrogrammia.

## Tiedostot

| Tiedosto / kansio | Sisältö |
|---|---|
| `Tekstigeneraattori.ipynb` / `.html` | Osa 1 |
| `Puheentunnistus.ipynb` / `.html` | Osa 2 |
| `Raportti.md` | Projektiraportti |
| `lataa_teksti.py` | Lataa ja siivoaa Sherlock Holmes -tekstin (`sherlock_puhdas.txt`) |
| `tokenizers/` | SentencePiece-mallit sanastoille 500–8000 |
| `sherlock_model.keras` | Koulutettu tekstigeneraattori |
| `voices/` | Ääninäytteet ja niiden käsikirjoitus |

HTML-versiot näyttävät notebookit tulosteineen ilman ajamista.
