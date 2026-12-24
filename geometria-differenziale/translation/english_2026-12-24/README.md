# *Lezioni di geometria differenziale*: the English of 24 December 2026

For Volume I there was an English of our edition, made between July and October 2026 and corrected on 22 December. It was accurate, but often stiff. On 24 December 2026 the running text was translated again from the Italian, and Volumes II and III were translated for the first time.

- [Bianchi_Volume_I_Before_and_After.pdf](Bianchi_Volume_I_Before_and_After.pdf): the whole preface of Volume I and three other places in three columns, the Italian, the first English and the new English.
- The whole first English of Volume I stands in the [reader in three languages](../../reader_italian_english_chinese) ([LaTeX](../../reader_italian_english_chinese/source/english.tex)).
- The full instructions to the translator, with the glossary: [INSTRUCTIONS.txt](INSTRUCTIONS.txt).

The new text is in the [reader in Italian and English](../../reader_italian_english) (`english-1.tex`, `english-2.tex`, `english-3.tex` in its source).

## How it was made

- **Translation:** GPT-6.2 Sol (OpenAI) at reasoning effort max, OpenAI Batch API, 31 requests, $9.39 ($3.34, $3.86 and $2.20 for the three volumes), for 5,587 paragraphs with some 225,000 words of Italian. It received whole paragraphs, with the displayed formulas in their places in the sentence, and returned the English words and the marks of the formulas; a script put the formulas back unchanged. The headings, the contents, the index, the title pages and the words inside displayed formulas are by Claude Opus 5.6 (Anthropic) at effort max.
- **What the instructions ask:** every sentence in full, nothing added and nothing left out; mistakes of the original translated as they stand and reported; the author as he would speak today, neither old-fashioned nor slangy; his images kept; exactly as formal as he meant to sound; technical words after the glossary; negations, conditions and quantifiers with their exact force.
- **Technical words** follow the English books of Bianchi's time, above all Eisenhart's *Treatise on the Differential Geometry of Curves and Surfaces* (1909). A few of them differ from the words of today: a surface obtained by bending another one is a "deform" of it, and "absolute curvature" of a curved space is its curvature as a space in itself. The [glossary](../../proofreading/glossary_italian_english.tsv) has all 156 terms, 151 of them with the book and page they come from.
- **Reading:** fifteen readers (Claude Opus 5.6 at effort medium) compared all of the new English with the Italian, paragraph by paragraph. 105 mistakes had been put into their copies on purpose, and they found 103 of them. Besides these they reported 143 places in the English; Claude Opus 5.6 at effort max looked at each of them and corrected the text where they were right.
- **Formulas:** compared with the Italian by script. They are the same, misprints included, apart from translated words inside them and the comma or full stop that the English sentence needs at the end of a formula.
- **References:** the targets of all references to sections, pages and formulas were compared in the two languages. This showed some references that the translating model had dropped, which the comparison of the formulas had not shown.
- **Misprints of the print:** in the words and references of the English the right reading stands; in the formulas the printed one, with a mark that leads to the [list](../../proofreading/misprints_of_the_print.tsv). Where a statement of Bianchi's is itself wrong, the English keeps his statement and the list says what is right.

D. H. Delphenich translated Chapters I, IV and X of Volume I into English in 2015 ([his site](https://www.neo-classical-physics.info/geometry.html)). We learned of his translations when ours was finished.

All of this is dedicated to the public domain under [CC0 1.0](../../../LICENSE).
