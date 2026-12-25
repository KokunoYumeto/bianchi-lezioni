# Proofreading of the *Lezioni di geometria differenziale*

## 24–25 December 2026: the three volumes in Italian and English

*Provenance note (25 December 2026):* The low Batch API fees for raw initial drafts (about USD 23 for Volumes II–III transcription drafts and USD 9.39 for the English translation draft) do **not** by themselves produce a verified edition. Every volume received substantial additional verification — full-volume visual or connected-component scan checks, independent local GPU OCR passes (**Marker / Surya**, previously mislabeled `dots.ocr` in Volume I notes), sign-by-sign audits, symbolic/numerical math checks, and multi-reader blind tests — all recorded below.

**The Italian**
- **Volume I (523 numbered pages, 543 scanned pages):** read whole page by page against scans of two Internet Archive copies on 22 December by Claude Opus 5.6 at effort max (see below; following earlier July–October 2026 transcription by GPT-5.6 Sol / OpenAI ChatGPT models, 27 October § 112 scan check by Claude Opus 5.5 max, and December pdfLaTeX form by Claude Fable 5.2 max). An independent local GPU OCR reading of all 543 scanned pages using **Marker (Surya OCR)** (`run_scan_ocr.py` / `marker_worker.py`) was then compared with our text: 4,890 differences, nearly all OCR mistakes. All 247 potentially real places were visually inspected on scan crops by Claude Opus 5.6 at effort max; 0 transcription errors were found, and 1 print misprint was added (p. 30 *da* for *dà*).
- **Volume II (594 numbered pages, 596 printed pages):**
  - Piloted on 20 pages (`72–75, 140–143, 202–205, 452–455, 581–582, 589–590`) checked sign by sign beside the scan by Claude Opus 5.6 at effort high.
  - Read from the scan by Claude Opus 5.6 at effort low (596 pages, 1 image/page) and Claude Haiku 5.5 at effort high (593 pages, 2 overlapping images/page). Haiku omitted 3 pages (`135, 139, 902`) and API credit ran out before the retry batch; Claude Opus 5.6 at effort high read those 3 pages directly sign by sign beside the scan (0 first-reader errors).
  - Claude Opus 5.6 at effort high visually inspected all **707 differences** across 334 pages on the full scans (enlarged where doubtful): 12 first-reader errors corrected; nearly all remaining differences were Haiku mistakes.
  - Programmatic structural check: braces, math delimiters, §§ 223–448 sequence, and TOC titles/pages.
  - **Exhaustive connected-component ink and sign audit across all 592 text pages** on full 4659×6659 scans (`tools/signs/` + visual contact-sheet review by Claude Opus 5.6 at effort high): all 106 `<, >, ≤, ≥` signs checked by eye (found p. 358 `≤` printed twice as inverted `≥`); 1,014 bars over letters checked (673 program-matched + 155 unmatched + ~1,500 letters with specks above checked by eye → 0 missed); 3,579 primes checked (2,250 program-matched + 375 unmatched + 460 speck candidates checked by eye → 0 missed); 98 `=, −, +, ±, ≡` with adjacent specks checked by eye → 0 missed.
  - **15 random pages** (`4, 10, 97, 109, 214, 276, 298, 323, 342, 348, 376, 521, 527, 532, 549`; 2.5%) read once more sign by sign beside the scan by Claude Opus 5.6 at effort high: 0 mistakes found.
  - **8 figures** redrawn in TikZ and visually laid beside the scan.
  - **Independent 20-page post-submission audit (25 December 2026, Gemini 4 Neon, extra high effort):** `pp. 241–260` (§§ 309–315; zero overlap with the 20 pilot, 3 Haiku-omitted, 15 random, or 12 corrected pages; 112 displayed equations, 185 inline formulas, 27 flagged print misprints) audited character by character against overlapping high-res half-page scan crops:
    - **0** mathematical, formula, sign, index, prime, bar, or print-misprint transcription errors.
    - **1 minor missing Italian accent:** p. 243 print has `conseguìti` (verified on zoom against `più`/`potrà`); transcribed as `conseguiti` (Opus-low noted it as `unclear`, but both Opus-low and Haiku-high wrote `conseguiti`, so text diff did not surface it).
    - **3 minor 1903 print-typography quirks** normalized silently: stray italic line-end fragments `i co-` (p. 242) and `l'ele-` (p. 246), and acute-like mark over `a` in `allora` (p. 257).
    - Together with the 20 pilot, 3 Haiku-omitted, and 15 random pages, **58 distinct pages of Volume II (9.7%)** have been audited sign by sign beside the scan.
- **Volume III (351 numbered pages, 355 printed pages, 364 scanned pages):**
  - 12-page pilot (`15–17, 92–93, 164–166, 250–251, 343, 348`) tested across GPT-6.2 Sol low/medium/high and GPT-6 Luna high.
  - Transcribed by GPT-6.2 Sol at reasoning effort high (355 pages), then **every one of the 355 pages read in full beside its scan, sign by sign**, by Claude Opus 5.6 at effort high (8 helpers + lead): 155 corrections (0.44/page).
  - **15 random pages** (`18, 27, 39, 55, 56, 64, 89, 146, 159, 183, 277, 280, 299, 301, 302`; 4.2%) independently re-read sign by sign by a fresh reader (Claude Opus 5.6 at effort high): 0 transcription errors (16 TeX double-script forms `x'_0^2` fixed globally).
  - A second machine reading by **GPT-6 Luna** at reasoning effort high (349 of 355 pages, 3,121 diffs on 346 pages) was triaged programmatically (`third.py`, `third2.py`) against a **third full-scan reading by local GPU OCR using Marker (Surya OCR, all 364 scanned pages, 91 jobs)**: ~2,060 supported our text, ~530 punctuation/brackets, ~240 agreed with Luna (mostly formula-tag placement). Claude Opus 5.6 at effort max visually inspected ~110 scan strips where both machine readings disagreed with our text or looked odd: 0 errors in our text (~270 obvious Luna noise diffs were not looked up).

**The English**
- **15 readers** (Claude Opus 5.6 at effort medium) compared every paragraph and footnote beside the Italian (5,587 paragraphs). **105 mistakes** had been planted in their copies on purpose, and they found **103** (102 counted by script + 1 reported under "unclear" with the right repair). Besides these they reported 143 places in the English (71 changes of meaning, 26 terms, 46 sentences that were hard to read) and 154 doubts about the print. Claude Opus 5.6 at effort max adjudicated each one.
- **Programmatic cross-checks:** formulas, author's notes, print page numbers, misprint marks, and reference targets compared between the two languages (`refcheck.py`, `inline_diff.py`); full 1,957-page layout/collision/gap scan (`pagescan.py`); post-display mid-sentence full-stop repair (`runon.py`, 14 stops fixed, `ccb5067005`).
- **Blind A/B voice test (Volume I, 24 December 2026):** 20 random passages comparing the earlier and new English by two blind readers preferred the new English 19–0–1 and 19–1–0.
- **Known minor English/markup issues logged by the 25 December audit (open for next text revision):**
  - 8 doubled-punctuation occurrences straddling an in-display footnote mark `\Fm` across English Volumes I–III (3 in Vol I, 4 in Vol II including p. 257 `\tgh v, \Fm;`, 1 in Vol III).
  - Vol II p. 242 English: stray misprint circle `\Sic{b242x}` remains on `P, Q` even though English already replaced the misprinted reference `(47*)` with "given after (47)".
  - Vol II p. 246 English: Italian `\RefS{1}{136s}{§~136*}` translated as unlinked "the section just cited"; Vol II p. 244 (IT & EN): second number in `(§§ 258, 259)` unlinked.
- Where only a word or a reference of the print is wrong, the English has what is meant. The formulas stand in the English as they are printed, with the same mark as in the Italian.

**The misprints of the print:** [misprints_of_the_print.tsv](misprints_of_the_print.tsv), 1,081 rows (Volume I 246, Volume II 497, Volume III 338), each with the right reading and the reason. The column "mistake in the mathematics" names 52 places where a result or a step is wrong and not only the printing.
- How an entry is confirmed: the scan shows that it is the book and not our copy, and the right reading follows from a calculation (algebra, `SymPy`, or numerical checks), from the same formula elsewhere in the work, or from the sentence itself.
- **Blind test of the list:** 66 invented entries were mixed with the 740 that call a formula, a statement, or a reference wrong, and given to **5 readers** (Claude Opus 5.6 at effort medium) together with the Italian text, without our reasons. They knew that some were invented, but not which. They recognized all 66 and confirmed 739 of the others; the last one (I, p. 396, a letter in Fig. 7) was settled on the scan. The invented entries were random changes of a sign, an index, or a number, and those are easier to see through than a fine mistake. Slips of spelling and the entries in the author's contents, index, and corrections were not tested in this way.
- Bianchi himself corrected five places of Volume I and eleven of Volume II on the last page of Volume II, and seven on the last page of Volume III. They are in the list, except the one for p. 507 of Volume I, which is already right in the copies used here.

**The glossary:** [glossary_italian_english.tsv](glossary_italian_english.tsv), 156 terms. For 151 of them the English word was looked up in the book named beside it ([works](glossary_works.tsv)); for the other five the table says why there is none.

The instructions to the readers, the planted mistakes, and the invented entries stand in full in [how_it_was_made.yaml](../how_it_was_made.yaml).

## 22 December 2026: Volume I in Italian, English and Chinese

The readings were made by Claude Opus 5.6 (Anthropic) at effort max, which also entered the corrections. The texts had been transcribed and translated by OpenAI models.

- Italian: read whole against the print, preface and printed pages 1–523, page by page, on scans of two copies, then cross-checked against a full 543-page local GPU OCR reading (**Marker / Surya**).
- English and Chinese: read whole against the corrected Italian, paragraph by paragraph. In the Chinese, 654 passages in chapters IX to XIV were translated anew from the Italian and then read once more against it.
- Compared by program in the three texts: 223 sections, 199 notes of the author, the page numbers of the print, the marks of misprints, and every formula, displayed and inline (9,203 in each language, chapters I–XIV).
- Figures: drawn anew in TikZ, from the equations of the curves where the text gives them, and compared with the scan.

Not followed up: punctuation at the ends of lines inside displayed formulas, single signs that did not print, and the accents over angles that are missing on pp. 397 and 398.

Files:

- [changes_italian.tsv](changes_italian.tsv), 1092 rows, [changes_english.tsv](changes_english.tsv), 1345 rows, [changes_chinese.tsv](changes_chinese.tsv), 1860 rows: the changes made to the texts of December 2026.
- The misprints of the print, then 229, stay in the text, are marked there with a small circle, and are listed in the appendix of that reader. The table above has them too.
