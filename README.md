# Luigi Bianchi, *Lezioni* — Italian text and English translation

Two works by Luigi Bianchi, in editions made by AI, whole in Italian and English: the three volumes of the *Lezioni di geometria differenziale* (1902, 1903, 1909) and the *Lezioni sulla teoria dei gruppi continui finiti di trasformazioni* (1903). Volume I of the first is here in Simplified Chinese too.

## *Lezioni di geometria differenziale*, Volumes I to III (Pisa: Spoerri, 1902, 1903 and 1909)

**Reader in Italian and English, 24 December 2026 (provenance updated 25 December 2026):** [PDF](geometria-differenziale/reader_italian_english/Bianchi_Lezioni_di_geometria_differenziale_I-III_Italian_English_Reader.pdf) (1,958 pages) · [LaTeX source](geometria-differenziale/reader_italian_english/source/) · [Hexagon 2612.02556](https://hexagonmath.org/2612.02556)

All three volumes in one document: title pages, prefaces, the thirty-four chapters and four notes, the 18 figures, the tables of contents, the index of Volumes I and II and Bianchi's own corrections. The letters at the head of a page and the page numbers of the print in the margin lead to the same place in the other language, and the author's references to sections and pages are links. The appendix has a glossary of 156 terms, a guide to the notation and the list of misprints.

**The words, side by side.** The glossary of this book is not a list for it alone: [the Italian words of all our books side by side](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/glossaries/side-by-side/italian.md) shows where the same word occurs in several of our books, what each has for it, and why, where they differ. Since 29 December 2026 that table is also the common list from which our translations start: one English word for one meaning, and the authors' own words kept with a note. Where this book has another English word for the same meaning, its next version takes the common one: 1 word (varietà: manifold).

- **The English is new.** Volumes II and III are in English here for the first time that we know of. Of Volume I we had an English that was accurate, but often stiff; it is unstiffened and revoiced. [Passages of Volume I before and after](geometria-differenziale/translation/english_2026-12-24/Bianchi_Volume_I_Before_and_After.pdf) · [how the English was made and read](geometria-differenziale/translation/english_2026-12-24/README.md)
- D. H. Delphenich translated Chapters I, IV and X of Volume I into English in 2015; [his translations](https://www.neo-classical-physics.info/geometry.html) are on his site. Ours was made from the Italian without them.
- **The Italian** keeps the spelling, the notation and the misprints of the print. A small circle marks a misprint and leads to the list.
- **1,081 misprints and slips** are listed with the right reading and the reason ([table](geometria-differenziale/proofreading/misprints_of_the_print.tsv)); in 52 of them the mathematics is wrong and not only the printing. How the texts and this list were checked is told in the [record of the proofreading](geometria-differenziale/proofreading/README.md).
- The whole way of working, with the instructions to the models, the tests and the costs: [how_it_was_made.yaml](geometria-differenziale/how_it_was_made.yaml).

### Volume I in Italian, English and Chinese

**Reader of 22 December 2026:** [PDF](geometria-differenziale/reader_italian_english_chinese/Bianchi_Geometria_differenziale_I_Italian_English_Chinese_Reader.pdf) (1,028 pages) · [LaTeX source](geometria-differenziale/reader_italian_english_chinese/source/)

It has the Chinese translation of Volume I, with an Italian–Chinese glossary and guides in Chinese, and the first English version. The Chinese glossary follows mainly the official list of mathematical terms 《数学名词》 (1993) and the dictionary 《数学辞海》 (2002).

### Earlier files of Volume I

The three files below are the versions of July to December 2026, one for each language. **The texts of the readers supersede them**; they do not have the corrections of 22 and 24 December 2026.

| | PDF | LaTeX |
| --- | --- | --- |
| Italian | [PDF](geometria-differenziale/pdf/Bianchi_Geometria_differenziale_I_Italiano.pdf) (356 pages) | [LaTeX](geometria-differenziale/tex/Bianchi_Geometria_differenziale_I_Italiano.tex) |
| English | [PDF](geometria-differenziale/pdf/Bianchi_Differential_Geometry_I_English.pdf) (355 pages) | [LaTeX](geometria-differenziale/tex/Bianchi_Differential_Geometry_I_English.tex) |
| Simplified Chinese | [PDF](geometria-differenziale/pdf/Bianchi_Differential_Geometry_I_Chinese.pdf) (320 pages) | [LaTeX](geometria-differenziale/tex/zh-hans/tex/Bianchi_Lezioni_geometria_differenziale_Volume_I_zh-Hans.tex) |

They build with `pdflatex`, run twice in `geometria-differenziale/tex/` (Italian and English), and with `lualatex tex/Bianchi_Lezioni_geometria_differenziale_Volume_I_zh-Hans.tex`, run twice in `geometria-differenziale/tex/zh-hans/` (Chinese, with the Fandol fonts of the TeX distribution).

## *Lezioni sulla teoria dei gruppi continui finiti di trasformazioni* (Pisa: Spoerri, 1903)

**Reader in Italian and English, 23 December 2026:** [PDF](gruppi-continui/reader_italian_english/Bianchi_Gruppi_continui_1903_Italian_English_Reader.pdf) (673 pages) · [LaTeX source](gruppi-continui/reader_italian_english/source/) · [about this edition](gruppi-continui/README.md)

Bianchi's course on Lie's theory of continuous groups, given at Pisa in 1902–1903 and printed from handwriting: all 708 pages, with the title page and the table of contents. As far as we know, this is its first English translation. The numbers in the margin and the letters at the head of each page link the two texts to each other. The appendix gives a glossary with its sources, a guide to the notation, the [slips of the manuscript](gruppi-continui/proofreading/slips_of_the_manuscript.tsv) with reasons, the [places where the mathematics itself is not right](gruppi-continui/proofreading/errors_in_the_mathematics.tsv), and the works that Bianchi names.

## How it was made

The low Batch API fees for raw first-pass drafts (about USD 23 for Volumes II–III raw readings and USD 9.39 for the English draft) do **not** by themselves produce a verified edition. Every volume underwent extensive independent re-reading, scan verification, mathematical checking, and programmatic auditing on top of the initial drafts:

- **Volume I (523 numbered pages, 543 scanned pages):** Initial transcription and first English and Chinese versions by OpenAI GPT-5.6 Sol in Codex and OpenAI models in ChatGPT at reasoning effort ultra (July–October 2026); § 112 checked against scans in all three languages by Claude Opus 5.5 at effort max (27 October 2026); first pdfLaTeX form by Claude Fable 5.2 at effort max (December 2026). On 22 December 2026 Claude Opus 5.6 (Anthropic) at effort max compared the entire Italian text page by page against scans of two Internet Archive copies, checked the first English and Chinese whole against the Italian, retranslated 654 Chinese passages of Chapters IX–XIV, drew the 10 TikZ figures, and compiled the first misprint list (229 entries). An independent local GPU OCR pass over all 543 scanned pages using **Marker (Surya OCR)** then produced 4,890 differences against our Italian text; Claude Opus 5.6 at effort max visually inspected all 247 potentially real places on scan crops (0 transcription errors found; 1 print misprint added, p. 30).
- **Volume II (594 numbered pages, 596 printed pages):** First piloted on 20 pages checked sign by sign beside the scan by Claude Opus 5.6 at effort high (23 December 2026). The full volume was then read by Claude Opus 5.6 at effort low (596 pages, Message Batches API) and Claude Haiku 5.5 at effort high (593 pages, two overlapping images per page; the 3 pages Haiku omitted — pp. 135, 139, and 902 — were read directly sign by sign beside the scan by Claude Opus 5.6 at effort high when API credit ran out, with 0 first-reader errors). Claude Opus 5.6 at effort high visually adjudicated all **707 differences** across 334 pages on full scans (12 first-reader corrections), ran structural/TOC checks, drew and scan-verified the 8 TikZ figures, verified all 436 initial misprint entries against context and symbolic/numerical calculations (`SymPy`), and ran an **exhaustive connected-component ink and sign sweep across all 592 text pages** on full 4659×6659 scans with visual contact-sheet review (all 106 `<, >, ≤, ≥` signs, catching p. 358 inverted `≥`; 1,014 overbars + ~1,500 speck candidates; 3,579 primes + 460 speck candidates; 98 `=, −, +, ±, ≡` speck candidates; 0 missed by readers). Fifteen random pages (2.5%) were then re-read sign by sign by Claude Opus 5.6 at effort high (0 errors). On 25 December 2026 Gemini 4 Neon (Google) at extra high effort independently audited 20 untouched pages (pp. 241–260, 112 displays, 185 inline formulas) against overlapping high-res half-page scans: 0 mathematical, formula, or print-misprint transcription errors, 1 minor missing grave accent (p. 243 *conseguìti*), and minor English markup/link issues (see [record of the proofreading](geometria-differenziale/proofreading/README.md)). In total, **58 distinct pages of Volume II (9.7%)** have been audited sign by sign beside the scan, on top of the 707-diff adjudication and the full-volume connected-component sign sweep.
- **Volume III (351 numbered pages, 355 printed pages, 364 scanned pages):** After a 12-page pilot across four settings, GPT-6.2 Sol at reasoning effort high (Batch API) produced the first reading; Claude Opus 5.6 at effort high (eight helpers and lead) then read **all 355 pages sign by sign beside the scan** (155 corrections, 0.44/page) and checked all 323 initial misprint entries against context and hand/numerical calculations. Fifteen random pages (4.2%) were independently re-read sign by sign by a fresh reader (Claude Opus 5.6 at effort high: 0 transcription errors; 16 TeX double-script forms fixed globally). A second machine reading by **GPT-6 Luna** at reasoning effort high (349 pages, 3,121 diffs) was then triaged against a third full-scan machine reading by local GPU OCR using **Marker (Surya OCR, all 364 scanned pages)**; Claude Opus 5.6 at effort max visually inspected ~110 scan strips where both machine readings disagreed with our text or looked odd (0 errors in our text; ~270 obvious Luna noise diffs left uninspected).
- **Combined English translation, misprint tests, and edition build (24 December 2026):** Running text (5,587 paragraphs, ~225,000 words) translated by OpenAI GPT-6.2 Sol at reasoning effort max (31 Batch API requests, USD 9.39) with displayed formulas stripped and reinserted unchanged by script; headings, contents, index, title pages, author's corrections, and display words by Claude Opus 5.6 at effort max. **Fifteen readers** (Claude Opus 5.6 at effort medium) compared every paragraph and footnote beside the Italian (catching 103 of 105 planted mistakes and reporting 143 English findings + 154 print doubts, all adjudicated by Claude Opus 5.6 at effort max). **Five blind readers** (Claude Opus 5.6 at effort medium) tested all 740 formula, statement, and reference misprint entries mixed with 66 invented entries without seeing our reasons (66/66 invented recognized, 739/740 real confirmed, 1 settled on scan). Claude Opus 5.6 at effort max expanded the list to 1,081 entries (52 mathematical errors verified by algebra/`SymPy`/numerical checks), compiled the 156-term glossary (151 checked at the cited page) and 74-entry notation guide, verified cross-language parity of formulas, notes, page marks, misprint marks, and reference targets, ran a full-book layout/collision scan and post-display period check (14 stops fixed), and set the reader. A blind A/B comparison of 20 random Volume I passages by two readers preferred the new English over the earlier version 19–0–1 and 19–1–0.

The *Gruppi continui* were transcribed and translated on 22 and 23 December 2026: read twice from the photographs by Claude Opus 5.6 and Claude Sonnet 5.6, both at effort low, translated by OpenAI GPT-6.2 Sol at reasoning effort max, and read again beside the Italian by Claude Opus 5.6 at effort high. The whole account is [here](gruppi-continui/README.md#how-it-was-made).

Floris Alderliefste coordinated the editions. Errors may remain. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/bianchi-lezioni/issues).

## Sources

- *Geometria differenziale*, Volume I: the scans of two copies on the Internet Archive, [lezionidigeomet00unkngoog](https://archive.org/details/lezionidigeomet00unkngoog) and [lezionidigeomet01unkngoog](https://archive.org/details/lezionidigeomet01unkngoog); Volume II: [lezionidigeomet01biangoog](https://archive.org/details/lezionidigeomet01biangoog) (all three Google digitizations); Volume III: the copy of the Bibliothèque nationale de France, [Gallica, bpt6k99687j](https://gallica.bnf.fr/ark:/12148/bpt6k99687j).
- *Gruppi continui*: the photographs of the TIB Hannover copy (shelfmark Mr.I 583), [doi:10.14463/GBV:885209656](https://doi.org/10.14463/GBV:885209656).

## Building the readers

Run `pdflatex main.tex` in the `source/` folder of a reader until the references settle (three runs). For the reader with Chinese no Chinese fonts are needed: the shapes of the characters (Noto Serif CJK and Noto Sans CJK, SIL Open Font License 1.1) stand in the source.

## Rights

Luigi Bianchi died in 1928, and the works appeared between 1902 and 1909. They are in the public domain in the European Union and in the United States. The transcriptions, translations and typesetting are dedicated to the public domain under [CC0 1.0](LICENSE). The letter shapes in `zh-glyphs.tex` and `zh-emph-glyphs.tex` come from Noto Serif CJK and Noto Sans CJK and stay under the SIL Open Font License 1.1, which stands at the top of both files.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
