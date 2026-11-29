# SALT-FG journal paper: submission notes

## Compile on Overleaf
1. New Project -> Upload Project -> choose `SALT-FG_IEEE_JBHI.zip`.
2. Main document: `main.tex`. Compiler: pdfLaTeX. Overleaf runs BibTeX automatically (uses `IEEEtran.bst`, built in).
3. Recompile twice if references show as `[?]`.

Files: `main.tex` (paper), `refs.bib` (58 references), `IEEEtran.cls` (IEEE journal class), `figures/` (25 vector PDF figures: sharp at any zoom; only the kidney photographs inside them are raster).

Float placement: a float barrier before the references keeps every figure and table ahead of the bibliography; figures sit near their first mention. The kidney-card figure is a full page on purpose.

## Target journal
| Option | Fit | Notes |
|---|---|---|
| **IEEE Journal of Biomedical and Health Informatics (J-BHI)** (first choice) | methods for clinical prediction, health informatics, uncertainty | IEEE journal format as used here; regular papers are 2-column; check the current page limit and over-length charges in the author guide |
| IEEE Transactions on Biomedical Engineering | modelling-heavy biomedical methods | expects stronger real-data validation |
| IEEE Journal of Translational Engineering in Health and Medicine | open access, translational | values deployment (MCP tool) |
| Outside IEEE: Computer Methods and Programs in Biomedicine; Artificial Intelligence in Medicine; npj Digital Medicine | | npj and JAMIA will ask for a large real cohort |

The main weakness reviewers will raise everywhere is the size of the real cohort (18 patients). A credentialed MIMIC-IV or hospital cohort would make the paper much stronger before submission.

## Consistency checks done
- Every number in the abstract, introduction, results tables and conclusion is taken from the result files in `ml/forecast/results/` (round 3 benchmark, `realdata_plus.json`, population tables). Headline numbers are defined once as macros at the top of `main.tex`.
- All 58 references are cited; every `\ref` has a label; braces, environments and math delimiters balance.
- 19 MIMIC patients met inclusion, 18 had forecast origins (stated in the data table and Section IV-C).
- 15 of 19 pre-set criteria passed; the 4 failures are listed in the criteria table and the text.

## Before submitting
- Add a corresponding author and ORCID iDs if the journal requires them.
- Run your institution's plagiarism checker (Turnitin/iThenticate) and an AI-text checker yourselves. The text was written fresh for this project, but no tool can promise a 0% score from a specific detector.
- Check figure resolution in the compiled PDF; the architecture figures come from the draw.io sources in `docs/architecture/`.
