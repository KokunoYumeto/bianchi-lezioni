# Luigi Bianchi, *Lezioni sulla teoria dei gruppi continui finiti di trasformazioni* (1903)

The whole book, in Italian and in English. As far as we know, this is its first English translation.

**Reader, 23 December 2026:** [PDF](reader_italian_english/Bianchi_Gruppi_continui_1903_Italian_English_Reader.pdf) (673 pages) · [LaTeX source](reader_italian_english/source/)

- These are the lectures that Bianchi gave at Pisa in 1902–1903. Only the title page and the table of contents were set in type. The 708 pages of the text are reproduced from handwriting.
- The book begins with the composition of two transformations. It goes on with Lie's three fundamental theorems, invariant varieties, transitive and primitive groups, the series of composition, the adjoint group, the similarity and the isomorphism of groups, differential invariants, and all the groups in one and two variables. The last two chapters use the theory for differential equations: first Lie's methods of integration, then the Galois theory of linear differential equations of Picard and Vessiot.
- The Italian keeps the spelling and the notation of the manuscript, and its slips of the pen. A small circle marks a slip and leads to the list; a raised S with a number marks an error in the mathematics.
- The English lets the reader hear a lecturer: he says where he stands and where he goes next, and he is exact about how much has been shown.
- The numbers in the margin are the page numbers of the original. They lead to the same page in the other language, and the letters at the head of a page lead to the same section.
- The appendix has a glossary of 84 terms with works in English that use them, a guide to the notation, a list of 398 slips of the manuscript with reasons, a table of 29 places where the mathematics itself is not right, and a list of the works that Bianchi names.

To set the reader, run pdfLaTeX on `main.tex` in the source folder until the references settle.

The lists are also here as tables: [glossary](glossary.tsv), [slips of the manuscript](proofreading/slips_of_the_manuscript.tsv), [errors in the mathematics](proofreading/errors_in_the_mathematics.tsv).

## How it was made

AI-transcribed, AI-translated and AI-edited on 22 and 23 December 2026.

- **Italian.** Claude Opus 5.6 (Anthropic) at effort low read all 708 pages, the title page and the table of contents from photographs of the original leaves. Claude Sonnet 5.6 at effort low read them a second time without seeing the first text. Claude Opus 5.6 at effort max compared the two readings and decided the differences on the photographs. Six pages that had been read once more on their own, for a trial, agree with the result word for word.
- **English.** OpenAI GPT-6.2 Sol at reasoning effort max (Batch API) translated the text. A program carried the formulas over from the Italian, so that they are the same in both languages except where a slip is corrected. Nine readers, Claude Opus 5.6 at effort high, then read the whole translation paragraph by paragraph beside the Italian and improved it in 95 places.
- **Slips of the manuscript.** The translator and the readers noted what could not be right, and each place was settled from the sense of the passage. Two are wrong volume numbers in Bianchi's references; they were found by comparison with the records of the journal at Crossref.
- **Errors in the mathematics.** The readers of the translation noted what seemed wrong to them, and Claude Opus 5.6 at effort max worked each place out again, with computer algebra where that was possible. Most are a condition that is missing or a step that is taken too quickly. Two weigh more: formula (33) on page 438 is false for p > 1, and the theorem on page 673 about the loss of one parameter is false as it is stated, though it is true for quadratures, and the chapter needs no more. No mathematician has checked the table so far.

The page about Bianchi's way of talking that the translator received is [here](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/method/authors/bianchi.md). The method is described in [METHOD.md](https://github.com/KokunoYumeto/modern-latex-manuscripts/blob/main/editions/METHOD.md).

Photographs: the copy of the TIB Hannover (shelfmark Mr.I 583), [doi:10.14463/GBV:885209656](https://doi.org/10.14463/GBV:885209656).

Until 23 December 2026 this folder held pages 1–116 only, in an earlier transcription and translation by OpenAI models. That Italian text had been reworded in many places, and the reader replaces it. The old files are in the [history of the repository](https://github.com/KokunoYumeto/bianchi-lezioni/tree/284fda71ac/gruppi-continui).

Errors may remain. Corrections are welcome through the [issues page](https://github.com/KokunoYumeto/bianchi-lezioni/issues).

## The second edition

A second edition with more sections came out in 1918 with the same publisher. Robert T. Jantzen has translated two sections of it, on the types of groups with three parameters ([his page on Bianchi](https://homepage.villanova.edu/robert.jantzen/bianchi/index.htm)). It was not used here.

## Rights

Luigi Bianchi died on 6 June 1928. The book of 1903 is in the public domain in the European Union and in the United States. The project dedicates its rights in the AI-produced transcription, translation, drawing, corrections and typesetting to the public domain under [CC0 1.0](../LICENSE). The edition is published for educational, non-profit purposes. If you hold rights in this work and object to its publication here, please open an issue and we will take it down.
