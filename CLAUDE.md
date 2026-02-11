# CLAUDE.md

## Repository Overview

This is a **pure data repository** containing the 10,000 most common English words ordered by frequency, derived from Google's Trillion Word Corpus via Peter Norvig's compilation. It is not actively maintained (last substantive update: 2019, last commit: 2021).

**Primary use case:** Training corpus for typing programs (e.g., Amphetype) and linguistic/NLP research.

## Repository Structure

```
google-10000-english.txt                       # Full 10,000 word list (original)
google-10000-english-usa.txt                   # American English variant
google-10000-english-no-swears.txt             # Original with swear words removed
google-10000-english-usa-no-swears.txt         # USA variant, no swear words
google-10000-english-usa-no-swears-short.txt   # 1-4 character words only
google-10000-english-usa-no-swears-medium.txt  # 5-8 character words only
google-10000-english-usa-no-swears-long.txt    # 9+ character words only
20k.txt                                        # Extended 20,000 word list
README.md                                      # Project documentation
LICENSE.md                                     # Licensing information
```

## Data Format

- **Plain ASCII text**, one word per line
- **Unix line endings** (LF)
- **Sorted by frequency** (descending) — most common words appear first (e.g., "the", "of", "and")
- **No metadata** — frequency counts have been stripped; the file contains only words
- No headers, no trailing blank lines expected

## File Variants

| Variant | Description | Line Count |
|---------|-------------|------------|
| Base list | Full 10,000 words from Google corpus | 10,000 |
| USA | American English spellings | 9,999 |
| No-swears | Filtered using three public swear-word lists | ~9,884–9,894 |
| Short/Medium/Long | Word-length subsets of USA no-swears list | varies |
| 20k | Extended list, 20,000 words | 20,000 |

## Development Workflow

There is **no build system, CI/CD, linting, or testing** in this repository. It is a static data collection.

- Changes are made by directly editing text files
- Contributions have historically been submitted via pull requests on GitHub
- The original frequency list was processed with: `sed 's/[0-9]*//g'`

## Key Conventions

- Word lists must remain **one word per line**, sorted by frequency descending
- The "no-swears" variants are filtered using word lists from: `reimertz/curse-words`, `MauriceButler/badwords`, and `LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words`
- Word-length lists are derived from the USA no-swears list: short (1–4 chars), medium (5–8 chars), long (9+ chars)
- All derived lists should preserve frequency ordering from the source list

## Licensing

Data is derived from the Google Web Trillion Word Corpus (Linguistic Data Consortium). Educational and personal/research use is permitted. Commercial use requires LDC licensing.
