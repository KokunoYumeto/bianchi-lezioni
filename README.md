# Luigi Bianchi, *Lezioni* — Italian text and English translation

Two works by Luigi Bianchi, in editions made by AI, whole in Italian and English: the three volumes of the *Lezioni di geometria differenziale* (1902, 1903, 1909) and the *Lezioni sulla teoria dei gruppi continui finiti di trasformazioni* (1903). Volume I of the first is here in Simplified Chinese too.

## *Lezioni di geometria differenziale*, Volumes I to III (Pisa: Spoerri, 1902, 1903 and 1909)

**Reader in Italian and English, 24 December 2026:** [PDF](geometria-differenziale/reader_italian_english/Bianchi_Lezioni_di_geometria_differenziale_I-III_Italian_English_Reader.pdf) (1,958 pages) · [LaTeX source](geometria-differenziale/reader_italian_english/source/) · [Hexagon 2612.02556](https://hexagonmath.org/2612.02556)

All three volumes in one document: title pages, prefaces, the thirty-four chapters and four notes, the 18 figures, the tables of contents, the index of Volumes I and II and Bianchi's own corrections. The letters at the head of a page and the page numbers of the print in the margin lead to the same place in the other language, and the author's references to sections and pages are links. The appendix has a glossary of 156 terms, a guide to the notation and the list of misprints.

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

OpenAI GPT-5.6 Sol, working in Codex, and OpenAI models in ChatGPT, at reasoning effort ultra, transcribed Volume I of the *Geometria differenziale* from the scans and translated it into English and Chinese between July and October 2026. On 27 October 2026 Claude Opus 5.5 (Anthropic) at effort max compared § 112 in all three languages with the scans. Claude Fable 5.2 (Anthropic) at effort max made a form for pdfLaTeX in December 2026. On 22 December 2026 Claude Opus 5.6 (Anthropic) at effort max compared the whole Italian text of Volume I with the print, read the English and the Chinese whole against the Italian, corrected the three texts, translated a large part of chapters IX to XIV into Chinese anew, drew the figures and made the reader in three languages.

Volume II was read from the scan twice on 23 December 2026, by Claude Opus 5.6 at effort low and by Claude Haiku 5.5 at effort high, and Claude Opus 5.6 at effort high looked up all 707 places where the two differed. Volume III was transcribed by OpenAI GPT-6.2 Sol at reasoning effort high and then read page by page beside the scan by Claude Opus 5.6 at effort high.

The English of all three volumes is by GPT-6.2 Sol at reasoning effort max, 24 December 2026. Fifteen readers (Claude Opus 5.6 at effort medium) compared all of it with the Italian. Claude Opus 5.6 at effort max decided on their findings, wrote the headings, the contents and the index in English, compiled the glossary, the guide to the notation and the list of misprints, and made the reader.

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
