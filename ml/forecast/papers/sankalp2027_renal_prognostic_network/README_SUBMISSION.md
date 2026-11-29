# SALT-FG for SANKALP 2027 (IEEE, ABV-IIITM Gwalior)

Two versions are in this folder:
- `main.tex` - full version with all results; compiled and checked at exactly 10 pages. SANKALP states 6 pages + 2 paid extra pages (8 maximum); submit 10 pages only if the organisers have confirmed it.
- `main_6page.tex` - fallback version within the free 6 pages.

SANKALP allows at most 6 pages plus 2 paid extra pages (8 in total). 10 pages is not allowed.

## Overleaf
New Project -> Upload Project -> this zip. Compiler: pdfLaTeX. Main file: `main.tex` (or set `main_6page.tex` as the main document in the menu). Recompile twice.

## If main.tex runs over the allowed length, trim in this order
1. Delete the kidney-image figure (Fig. with Wikimedia credits) and the parameter table.
2. Fig. 4 (transition matrices by risk): delete the figure and its two references in the text.
3. Table I: drop the Hoerger and G-Transformer rows.

## Submission
PDF only, max 10 MB, through Microsoft CMT (cmt3.research.microsoft.com/SANKALP2027). Deadline: 30 November 2026. Suggested track: ML Paradigms and Computer Vision. Similarity must be below 20-25% excluding references: run Turnitin first.

## Notes
- CRPS is in eGFR units (mL/min/1.73 m2), not a probability; values of about 3 are correct.
- Do not submit to SANKALP and the J-BHI journal at the same time.
- The paper cites our ICMLDE 2026 SALT paper as prior work.
