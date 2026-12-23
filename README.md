# Luigi Bianchi, *Lezioni* — Italian text, English and Chinese translations

Two lecture courses by Luigi Bianchi, in editions made by AI: Volume I of the second edition of the *Lezioni di geometria differenziale* (1902), complete in Italian, English and Simplified Chinese, and the *Lezioni sulla teoria dei gruppi continui finiti di trasformazioni* (1903), complete in Italian and English.

## *Lezioni di geometria differenziale*, second edition, Volume I (Pisa: Spoerri, 1902)

**Reader in Italian, English and Chinese, 22 December 2026:** [PDF](geometria-differenziale/reader_italian_english_chinese/Bianchi_Geometria_differenziale_I_Italian_English_Chinese_Reader.pdf) (1,028 pages) · [LaTeX source](geometria-differenziale/reader_italian_english_chinese/source/) · [Hexagon 2612.02556](https://hexagonmath.org/2612.02556)

The reader holds the whole volume three times: title page, preface, the fourteen chapters with their 223 sections, the ten figures and the table of contents. The contents, the page numbers of the print in the margin and the letters at the head of each page link the three texts to each other, and the author's references to sections and pages are links. An appendix gives an Italian–English and an Italian–Chinese glossary, guides to the notation, a list of persons, and a list of the 229 misprints of the print. The glossaries name the works the terms are taken from. In English these are mainly Eisenhart's *Treatise on the Differential Geometry of Curves and Surfaces* (1909), in Chinese the official list of mathematical terms 《数学名词》 (1993) and the dictionary 《数学辞海》 (2002).

- The Italian keeps the spelling, the notation and the misprints of the print. A small circle marks a misprint and leads to the list.
- The Italian has been read whole against the print, and the English and the Chinese whole against the Italian ([record of the proofreading](geometria-differenziale/proofreading/README.md)).
- Volumes II (1903) and III (1909) are not transcribed.

### Earlier files

The three files below are the versions of July to December 2026, one for each language. **The texts of the reader supersede them**; they do not have the corrections of 22 December 2026.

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

OpenAI GPT-5.6 Sol, working in Codex, and OpenAI models in ChatGPT, at reasoning effort ultra, transcribed the *Geometria differenziale* from the scans and translated it between July and October 2026. The Chinese was translated from the Italian, with the English as an aid. Floris Alderliefste coordinated the edition.

On 27 October 2026 Claude Opus 5.5 (Anthropic) at effort max compared §112 of the *Geometria differenziale* in all three languages with the scans; text and formulas agreed. Claude Fable 5.2 (Anthropic) at effort max made a form of the *Geometria differenziale* for pdfLaTeX in December 2026.

On 22 December 2026 Claude Opus 5.6 (Anthropic) at effort max compared the whole Italian text of the *Geometria differenziale* with the print, read the English and the Chinese whole against the Italian, corrected the three texts, translated a large part of chapters IX to XIV into Chinese anew, drew the figures, compiled the glossaries, the notation guides and the list of misprints, and made the reader.

The *Gruppi continui* were transcribed and translated anew on 22 and 23 December 2026: read twice from the photographs by Claude Opus 5.6 and Claude Sonnet 5.6, both at effort low, translated by OpenAI GPT-6.2 Sol at reasoning effort max, and read again beside the Italian by Claude Opus 5.6 at effort high. The whole account is [here](gruppi-continui/README.md#how-it-was-made).

Errors may remain. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/bianchi-lezioni/issues).

## Sources

- *Geometria differenziale*: the scans of two copies on the Internet Archive, [lezionidigeomet00unkngoog](https://archive.org/details/lezionidigeomet00unkngoog) and [lezionidigeomet01unkngoog](https://archive.org/details/lezionidigeomet01unkngoog) (Google digitizations).
- *Gruppi continui*: the photographs of the TIB Hannover copy (shelfmark Mr.I 583), [doi:10.14463/GBV:885209656](https://doi.org/10.14463/GBV:885209656).

## Building the readers

Run `pdflatex main.tex` in the `source/` folder of a reader until the references settle (three runs). No Chinese fonts are needed: the shapes of the characters (Noto Serif CJK and Noto Sans CJK, SIL Open Font License 1.1) stand in the source.

## Rights

Luigi Bianchi died in 1928, and the two works appeared in 1902 and 1903. They are in the public domain in the European Union and in the United States. The transcriptions, translations and typesetting are dedicated to the public domain under [CC0 1.0](LICENSE). The letter shapes in `zh-glyphs.tex` and `zh-emph-glyphs.tex` come from Noto Serif CJK and Noto Sans CJK and stay under the SIL Open Font License 1.1, which stands at the top of both files.

---

[Sponsor this work](https://github.com/sponsors/KokunoYumeto)
