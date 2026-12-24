# Proofreading of the *Lezioni di geometria differenziale*

## 24 December 2026: the three volumes in Italian and English

**The Italian**
- Volume I (523 pages): read whole against the print on 22 December (see below). A machine reading of the whole scan (dots.ocr) was then compared with our text: 4,890 differences, nearly all of them mistakes of the machine. The 247 places where our text could have been wrong were looked up in the scan; none was.
- Volume II (594 pages): read from the scan twice, by Claude Opus 5.6 at effort low and by Claude Haiku 5.5 at effort high. Claude Opus 5.6 at effort high looked up all 707 places where the two differed; twelve mistakes of the first reading were corrected. Fifteen pages drawn at random (4, 10, 97, 109, 214, 276, 298, 323, 342, 348, 376, 521, 527, 532, 549) were then read once more beside the scan, sign by sign, and no mistake was found.
- Volume III (351 pages and the preface): transcribed by GPT-6.2 Sol at reasoning effort high, then every page read in full beside its picture by Claude Opus 5.6 at effort high, with 155 corrections. Fifteen pages drawn at random (18, 27, 39, 55, 56, 64, 89, 146, 159, 183, 277, 280, 299, 301, 302) were read once more: no mistake. A second machine reading (GPT-6 Luna) differed from the finished text at 3,121 places, nearly always by its own mistakes; about 110 were looked up in the scan and showed no error in our text, and about 270 doubtful ones were not looked up.

**The English**
- Fifteen readers (Claude Opus 5.6 at effort medium) compared all of it with the Italian, 5,587 paragraphs with the notes. 105 mistakes had been put into their copies on purpose, and they found 103. Besides these they reported 143 places in the English (71 changes of meaning, 26 terms, 46 sentences that were hard to read) and 154 doubts about the print. Claude Opus 5.6 at effort max decided on each of them.
- Compared by program in the two languages: the formulas, the author's notes, the page numbers of the print, the marks of misprints and the targets of all references.
- Where only a word or a reference of the print is wrong, the English has what is meant. The formulas stand in the English as they are printed, with the same mark as in the Italian.

**The misprints of the print:** [misprints_of_the_print.tsv](misprints_of_the_print.tsv), 1,081 rows (Volume I 246, Volume II 497, Volume III 338), each with the right reading and the reason. The column "mistake in the mathematics" names 52 places where a result or a step is wrong and not only the printing.
- How an entry is confirmed: the scan shows that it is the book and not our copy, and the right reading follows from a calculation, from the same formula elsewhere in the work, or from the sentence itself.
- A test of the list: 66 invented entries were mixed with the 740 that call a formula, a statement or a reference wrong, and given to five readers (Claude Opus 5.6 at effort medium) together with the Italian text, without our reasons. They knew that some were invented, but not which. They recognized all 66 and confirmed 739 of the others; the last one (I, p. 396, a letter in Fig. 7) was settled on the scan. The invented entries were random changes of a sign, an index or a number, and those are easier to see through than a fine mistake. Slips of spelling and the entries in the author's contents, index and corrections were not tested in this way.
- Bianchi himself corrected five places of Volume I and eleven of Volume II on the last page of Volume II, and seven on the last page of Volume III. They are in the list, except the one for p. 507 of Volume I, which is already right in the copies used here.

**The glossary:** [glossary_italian_english.tsv](glossary_italian_english.tsv), 156 terms. For 151 of them the English word was looked up in the book named beside it ([works](glossary_works.tsv)); for the other five the table says why there is none.

The instructions to the readers, the planted mistakes and the invented entries stand in full in [how_it_was_made.yaml](../how_it_was_made.yaml).

## 22 December 2026: Volume I in Italian, English and Chinese

The readings were made by Claude Opus 5.6 (Anthropic) at effort max, which also entered the corrections. The texts had been transcribed and translated by OpenAI models.

- Italian: read whole against the print, preface and printed pages 1–523, page by page, on scans of two copies.
- English and Chinese: read whole against the corrected Italian, paragraph by paragraph. In the Chinese, 654 passages in chapters IX to XIV were translated anew from the Italian and then read once more against it.
- Compared by program in the three texts: 223 sections, 199 notes of the author, the page numbers of the print, the marks of misprints, and every formula, displayed and inline (9,203 in each language, chapters I–XIV).
- Figures: drawn anew in TikZ, from the equations of the curves where the text gives them, and compared with the scan.

Not followed up: punctuation at the ends of lines inside displayed formulas, single signs that did not print, and the accents over angles that are missing on pp. 397 and 398.

Files:

- [changes_italian.tsv](changes_italian.tsv), 1092 rows, [changes_english.tsv](changes_english.tsv), 1345 rows, [changes_chinese.tsv](changes_chinese.tsv), 1860 rows: the changes made to the texts of December 2026.
- The misprints of the print, then 229, stay in the text, are marked there with a small circle, and are listed in the appendix of that reader. The table above has them too.
