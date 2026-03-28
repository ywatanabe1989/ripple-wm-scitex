# SciTeX Writer Migration Plan

## Paper Overview

**Title:** Hippocampal Neural Fluctuations Between Memory Encoding and Retrieval States During a Working Memory Task in Humans

**Authors:** Yusuke Watanabe (corresponding), Yuji Ikegaya, Takufumi Yanagisawa

**Previous Journal:** Heliyon (withdrawn from peer review)

**Keywords:** working memory, memory load, hippocampus, sharp-wave ripples, humans

**Figures:** 7 main figures (TIF + PNG + TEX captions), 1 disabled (Figure 06 prefixed with `_`)
**Tables:** 3 tables (CSV + TEX)
**Bibliography:** ~1634 lines in bibliography.bib

---

## Current Structure -> SciTeX Writer Structure Mapping

### Shared Resources: `manuscript/src/` -> `scitex-writer/00_shared/`

| Current File | SciTeX Target |
|---|---|
| `src/title.tex` | `00_shared/title.tex` |
| `src/authors.tex` | `00_shared/authors.tex` |
| `src/journal_name.tex` | `00_shared/journal_name.tex` |
| `src/keywords.tex` | `00_shared/keywords.tex` |
| `src/bibliography.bib` + `manuscript/bibliography.bib` | `00_shared/bib_files/bibliography.bib` |
| `src/styles/` (columns, packages, formatting, bibliography) | `00_shared/latex_styles/` |

### Manuscript Content: `manuscript/src/` -> `scitex-writer/01_manuscript/contents/`

| Current File | SciTeX Target |
|---|---|
| `src/abstract.tex` | `01_manuscript/contents/abstract.tex` |
| `src/introduction.tex` | `01_manuscript/contents/introduction.tex` |
| `src/methods.tex` | `01_manuscript/contents/methods.tex` |
| `src/results.tex` | `01_manuscript/contents/results.tex` |
| `src/discussion.tex` | `01_manuscript/contents/discussion.tex` |
| `src/data_availability.tex` | `01_manuscript/contents/data_availability.tex` |
| `src/additional_info.tex` | `01_manuscript/contents/additional_info.tex` |
| `src/highlights.tex` | `01_manuscript/contents/highlights.tex` |
| `src/graphical_abstract.tex` | `01_manuscript/contents/graphical_abstract.tex` |
| `src/wordcount.tex` | `01_manuscript/contents/wordcount.tex` |
| `manuscript/main.tex` | `01_manuscript/manuscript.tex` (rewritten to use SciTeX paths) |

### Figures: `manuscript/src/figures/` -> `scitex-writer/01_manuscript/contents/figures/`

| Current File | SciTeX Target |
|---|---|
| `Figure_ID_01.tex` .. `Figure_ID_07.tex` | `contents/figures/caption_and_media/01_*.tex` .. `07_*.tex` |
| `Figure_ID_01.tif` .. `Figure_ID_07.tif` | Keep as TIF source; generate JPG for compilation |
| `Figure_ID_*.png` | `contents/figures/caption_and_media/jpg_for_compilation/` (convert to JPG) |
| `All_Figures.tex` | `contents/figures/compiled/FINAL.tex` |

### Tables: `manuscript/src/tables/` -> `scitex-writer/01_manuscript/contents/tables/`

| Current File | SciTeX Target |
|---|---|
| `Table_ID_01.tex` .. `Table_ID_03.tex` | `contents/tables/caption_and_media/01_*.tex` .. `03_*.tex` |
| `Table_ID_01.csv` .. `Table_ID_03.csv` | Keep alongside TEX files |

### Revision: `revision/` -> `scitex-writer/03_revision/`

The existing `revision/` directory content can be mapped into `03_revision/contents/` following SciTeX reviewer/editor structure.

---

## What Needs to Change

### Phase 1: Content Migration (no rewriting)
1. Copy all section TEX content into SciTeX directory layout
2. Copy bibliography into `00_shared/bib_files/`
3. Copy figure TIF/PNG files; convert to JPG for compilation
4. Copy table TEX+CSV files
5. Update `\input{}` paths in `manuscript.tex` to use SciTeX conventions
6. Update `\journal{}` from Heliyon to new target
7. Adapt LaTeX style files (columns, packages, formatting) to SciTeX `00_shared/latex_styles/`

### Phase 2: Verification
1. Compile manuscript via `scitex writer compile` to confirm no LaTeX errors
2. Verify all figures render correctly
3. Verify bibliography resolves all citations
4. Compare compiled PDF against original `compiled.pdf` for content fidelity

### Phase 3: Journal Adaptation
1. Update `journal_name.tex` for target journal
2. Adjust formatting/style files per journal guidelines
3. Use `scitex writer guideline-build` if journal template available

---

## Journal Candidates for Resubmission

The paper covers hippocampal sharp-wave ripples and working memory using human iEEG data. Suitable targets (roughly ordered by fit):

| Journal | IF (~) | Fit | Notes |
|---|---|---|---|
| **eLife** | ~7.7 | High | Open access, neuroscience focus, no page limits |
| **Journal of Neuroscience** | ~5.3 | High | Core systems neuroscience, strong human ephys tradition |
| **Cerebral Cortex** | ~3.7 | High | Memory/hippocampus focus, good fit for iEEG |
| **NeuroImage** | ~5.7 | Medium-High | Strong on methods + neural data, accepts human iEEG |
| **PLOS Computational Biology** | ~4.3 | Medium | If computational angle (GPFA) is emphasized |
| **Hippocampus** | ~3.4 | High | Specialist journal, perfect topical match |
| **Communications Biology** | ~5.9 | Medium-High | Nature family, open access, broad neuro audience |
| **iScience** | ~5.8 | Medium | Cell Press open access, multidisciplinary |

**Recommendation:** eLife or Journal of Neuroscience as primary targets. Hippocampus as a strong fallback with near-guaranteed topical fit.

---

## bioRxiv Update Plan

1. After SciTeX migration is complete and compiles cleanly, update the bioRxiv preprint
2. Remove any Heliyon-specific formatting from the preprint version
3. Add a note: "This manuscript has been withdrawn from Heliyon and is being prepared for resubmission"
4. Update version number on bioRxiv after journal selection is finalized

---

## Repo Structure After Migration

```
ripple-wm-scitex/
  manuscript/            # Original (preserved for reference)
  revision/              # Original revision (preserved)
  scitex-writer/         # SciTeX writer project
    00_shared/           # Shared: title, authors, bib, styles
    01_manuscript/       # Main manuscript content
    02_supplementary/    # Supplementary materials (if any)
    03_revision/         # Revision documents (from revision/)
    config/              # Compilation configs
    compile.sh           # One-command compilation
```

---

## Status

- [x] GitHub repo created: https://github.com/ywatanabe1989/ripple-wm-scitex
- [x] All original content pushed (main + develop branches)
- [x] SciTeX writer template initialized at `scitex-writer/`
- [x] Content migration (Phase 1)
- [ ] Compilation verification (Phase 2)
- [ ] Journal selection and adaptation (Phase 3)
- [ ] bioRxiv update
