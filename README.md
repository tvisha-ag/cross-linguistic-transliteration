# Cross-Linguistic Script Transliteration

A rule-based NLP pipeline that converts **Hindi (Devanagari)** and **Telugu** 
script into Phonetic Roman (Romanized English), with linguistically-grounded 
schwa deletion and phonetic ambiguity analysis.

Research inspired by the work of the **Language Technologies Research Centre 
(LTRC), IIT Hyderabad** on Indian language phonology and grapheme-to-phoneme systems.

## Live Demo
https://yourusername.github.io/cross-linguistic-transliteration

## Features
- Full Unicode mapping tables for Devanagari and Telugu (consonants, vowels, 
  matras, conjuncts, halant)
- **Schwa deletion engine** based on Ohala (1983) and Pandey (1990):
  - Rule 1 — Word-final: suppress inherent /a/ at word boundary
  - Rule 2 — Pre-cluster: suppress /a/ before consonant clusters
  - Rule 3 — Protection: long vowels (aa, ii, uu, ai, au) are never deleted
- **Phonetic ambiguity detector** that flags retroflex vs dental collisions 
  per character (ट/त, ड/द, ण/न, ళ)
- Auto-detection of input script via Unicode block range
- Interactive web interface with real-time transliteration and research annotations

## Research Angle

### Schwa Deletion — The Core NLP Challenge
Every Devanagari consonant carries an implicit /a/ vowel. In spoken Hindi, 
many are suppressed — but naïve transliteration retains them all:

| Written | Naïve | Correct |
|---------|-------|---------|
| कमल | kamala ✗ | kamal ✓ |
| विद्यालय | vidayaalaya ✗ | vidyaalay ✓ |
| भारत | bharata ✗ | bharat ✓ |

Rule-based approaches (Pandey, 1990) achieve ~78% accuracy. 
Modern Seq2Seq G2P models reach ~94% (Bhat et al., EMNLP 2018).

### The Retroflex Problem
Hindi and Telugu both contrast retroflex [ʈ ɖ ɳ] vs dental [t d n] consonants. 
English has no retroflex series — so plain-text Romanization loses this distinction:

| Script | IPA | Our Roman | IAST |
|--------|-----|-----------|------|
| ट ड ण (retroflex) | [ʈ] [ɖ] [ɳ] | t d n | ṭ ḍ ṇ |
| त द न (dental) | [t] [d] [n] | t d n | t d n |
| ళ (Telugu lateral) | [ɭ] | ll | ḷ |

IAST diacritics preserve the contrast for academic use; this tool uses 
plain-ASCII conventions aligned with LTRC's practical NLP pipeline standards.

## Tech Stack
- **Python** — core engine (`transliterate.py`), no external dependencies
- **Regex** — schwa deletion rules and phonotactic pattern matching
- **Unicode** — script detection via block ranges (U+0900–U+097F Devanagari, U+0C00–U+0C7F Telugu)
- **HTML/CSS/JS** — interactive interface (same engine ported, zero dependencies)

## Setup
```bash
python transliterate.py
```
No pip installs required — pure Python standard library.

## Files
| File | Description |
|------|-------------|
| `transliterate.py` | Core Python engine with mapping tables, schwa deletion, ambiguity detection, test suite |
| `index.html` | Standalone interactive web interface |

## References
- Ohala, M. (1983). *Aspects of Hindi phonology*. Motilal Banarsidass.
- Pandey, P. K. (1990). *Hindi schwa deletion*. Lingua, 82(4).
- Bhat, I. A. et al. (2018). Universal Transliteration. EMNLP 2018.
- LTRC, IIIT Hyderabad — https://ltrc.iiit.ac.in
