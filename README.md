# The Treasury of David

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A complete, structured Markdown edition of Charles Haddon Spurgeon's classic seven-volume exposition of the Book of Psalms, *The Treasury of David* (1869–1885). Combining Spurgeon's own verse-by-verse devotional commentary with curated extracts from Puritan and Reformed writers ("Explanatory Notes & Quaint Sayings"), homiletical outlines ("Hints to the Village Preacher" / "Hints to Preachers"), and bibliographies of earlier Psalm literature, this repository provides the text in portable, human-readable Markdown with Hugo-compatible YAML front matter for easy reading and integration into Markdown editors, e-readers, note-taking apps, and static site generators.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Charles Haddon Spurgeon (1834–1892) |
| **Composition Date** | 1869–1885 |
| **Original Language** | English (with occasional Hebrew, Greek, and Latin phrases preserved in the text) |
| **Edition / Translator** | Seven-Volume Complete Edition (Markdown digital edition; includes extracts from historical writers compiled by Spurgeon, with research assistance by John L. Keys, Latin translations assisted by W. Durban, B.A., and homiletical hints contributed in part by Rev. George Rogers and Pastors' College brethren, as noted in the volume prefaces) |
| **Repository Type** | Commentary |

## File Structure

All 150 Psalms and all seven volume prefaces are organized across seven volume directories (`187` Markdown content files excluding `README.md`: `9` `_index.md` files, `7` `preface.md` files, `149` single-file Psalms, and `22` eight-verse section files for Psalm 119):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── volume-1/
│   ├── _index.md
│   ├── preface.md
│   ├── psalm-1.md
│   └── ... (psalm-26.md; 26 Psalms)
├── volume-2/
│   ├── _index.md
│   ├── preface.md
│   ├── psalm-27.md
│   └── ... (psalm-52.md; 26 Psalms)
├── volume-3/
│   ├── _index.md
│   ├── preface.md
│   ├── psalm-53.md
│   └── ... (psalm-78.md; 26 Psalms)
├── volume-4/
│   ├── _index.md
│   ├── preface.md
│   ├── psalm-79.md
│   └── ... (psalm-103.md; 25 Psalms)
├── volume-5/
│   ├── _index.md
│   ├── preface.md
│   ├── psalm-104.md
│   └── ... (psalm-118.md; 15 Psalms)
├── volume-6/
│   ├── _index.md
│   ├── preface.md
│   ├── psalm-119/
│   │   ├── _index.md
│   │   ├── verses-1-8.md
│   │   └── ... (verses-169-176.md; 22 eight-verse sections)
│   ├── psalm-120.md
│   └── ... (psalm-124.md; 6 Psalms total)
└── volume-7/
    ├── _index.md
    ├── preface.md
    ├── psalm-125.md
    └── ... (psalm-150.md; 26 Psalms)
```

## Original Sources

* **Primary Source Edition:** Charles H. Spurgeon, *The Treasury of David*, 7 vols. (London: Passmore & Alabaster, 1869–1885). CCEL upstream print basis: *Treasury of David*, 6 vols. (New York: Marshall Brothers, Ltd., 1869; LCCN `BS1430`).
* **Digital Facsimile / Upstream Corpus:**
  * Commentary text content: Christian Classics Ethereal Library (CCEL), 6-volume online edition ([Vol. 1](https://www.ccel.org/ccel/spurgeon/treasury1.html), [Vol. 2](https://www.ccel.org/ccel/spurgeon/treasury2.html), [Vol. 3](https://www.ccel.org/ccel/spurgeon/treasury3.html), [Vol. 4](https://www.ccel.org/ccel/spurgeon/treasury4.html), [Vol. 5](https://www.ccel.org/ccel/spurgeon/treasury5.html), [Vol. 6](https://www.ccel.org/ccel/spurgeon/treasury6.html)).
  * Volume prefaces and seven-volume Psalm distribution: [Grace Gems — The Treasury of David](https://gracegems.org/Spurgeon/Treasury%20of%20David.htm).
* **Secondary Sources:** [Romans 4:5 — The Treasury of David](https://www.romans45.org/spurgeon/treasury/treasury.htm) and [TreasuryOfDavid.com](https://www.treasuryofdavid.com/en) (consulted as supplementary and backup references).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled and formatted into Markdown from public-domain online transcriptions: commentary text content is taken from CCEL (Vols. 1–6), structured according to the seven-volume Psalm distribution and volume prefaces from Grace Gems, with Romans 4:5 and TreasuryOfDavid.com consulted as supplementary and backup references.
* **Spelling & Punctuation:** Preserves 19th-century British English orthography (e.g., *honour*, *favour*, *labour*, *Saviour*, *endeavour*, *colour*, *behaviour*), King James Version (KJV) archaic forms (*walketh*, *doeth*, *hath*, *thou*, *thee*), and original early-modern spellings within quoted Puritan extracts. Punctuation mixes Unicode em-dashes (`—`) with HTML character entities (`&mdash;`, `&ndash;`, `&nbsp;`, `&amp;`); minor upstream transcription artifacts (such as irregular quotation-mark spacing and occasional entity typos) remain in places.
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; content is organized by volume, Psalm, and verse (or eight-verse acrostic stanza in Psalm 119).
* **Omissions & Alterations:** All 150 Psalms, all seven volume prefaces, curated extracts, homiletical hints, and historical Psalm bibliographies (79 `Works Upon ...` sections) are preserved without intentional abridgment. Formatting adds Hugo YAML front matter, Markdown headings, and Scripture blockquotes. Occasional Hebrew and Greek words are preserved in UTF-8 Unicode alongside Latin phrases.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `group`, `meta`, `toc`, `author`, `year`, `listStyle`, and `cascade` where applicable).
* **Reference System:**
  * Organized under `volume-<1-7>/psalm-<n>.md`, with Psalm 119 housed in `volume-6/psalm-119/` (`_index.md` for its title/overview/bibliography plus 22 stanza files `verses-1-8.md` through `verses-169-176.md`).
  * Standard Psalm files follow the heading hierarchy: `# Psalm <n>` → introductory `**Title &mdash;**` / `**Division &mdash;**` paragraphs → `## Exposition` (with `### Verse <n>` or `### Verses <n> & <m>` subheadings) → `## Explanatory Notes & Quaint Sayings` → `## Hints to the Village Preacher` → optional `## Works Upon ...` bibliography.
  * Psalm 119 stanza files use `# Verses <start>-<end>` → `## Exposition Verse <n>` → `### Explanatory Notes and Quaint Sayings` and `### Hints to Preachers` under each verse.
* **Annotations & Apparatus:**
  * `> ...` blockquotes frame quoted KJV Scripture verses (with KJV supplied words in `*italics*`).
  * `**Verse <n> &mdash;**` and `**Whole Psalm &mdash;**` bold lead-ins introduce individual notes and homiletical hints, with source attributions formatted as `&mdash; *Author, Year.*` (or `&ndash; *C. H. Spurgeon*` in prefaces).
  * `[...]` square brackets appear sparingly (12 files) for editorial clarifications, alternate renderings, and bibliographic notes carried over from the source text (e.g., `[a check upon-Ed.]`).
  * `*italics*` denote quoted Scripture phrases under comment, emphasis, foreign phrases, and author/work citations.
  * HTML named entities (`&mdash;`, `&ndash;`, `&nbsp;`, `&amp;`) are used alongside Unicode dashes (`—`), apostrophes (`’`), and inline Greek/Hebrew script. No Markdown footnotes (`[^1]`), inline page markers, or internal links are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). The Treasury of David (Digital Edition). GitHub.
https://github.com/lyteword/chspurgeon-tod
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical work (*The Treasury of David*, 1869–1885, by Charles H. Spurgeon, d. 1892) is in the **Public Domain** worldwide (published prior to 1931 in the United States and author deceased more than 70 years ago under life+70 copyright terms).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
