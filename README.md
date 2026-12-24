# Yang–Mills Existence and Mass Gap

**A Conditional Reduction of the Jaffe–Witten Problem to Four Open Inputs**

Roger Cooperman ([ORCID](https://orcid.org/0009-0009-5011-2135)) and A.E. Petrunina V.V. ([ORCID](https://orcid.org/0009-0002-4595-736X))
XISOSIS · Vienna · 24 December 2026

- GitHub: <https://github.com/teknoquants/YANG-MILLS-EXISTENCE-AND-MASS-GAP-FOR-SU-2-AND-COMPACT-SIMPLE-GROUPS-IN-FOUR-DIMENSIONS>
- DOI: <https://doi.org/10.5281/zenodo.25604533>
- alphaXiv: <https://www.alphaxiv.org/abs/2612.yang-mills-existence-mass-gap>

## What this paper is

The Yang–Mills problem asks for a mathematically complete four-dimensional quantum gauge theory whose lowest excitation has strictly positive energy (a "mass gap").

**This paper does not solve that problem.** It reduces it to four precisely stated inputs, which remain unproved. If all four hold, nine lemmas give a theory that satisfies the Osterwalder–Schrader axioms, has a unique vacuum and a positive mass gap, and is not a free gauge theory.

## The four open inputs

1. **Renormalisation flow** (Lemma 2, items 3 to 5): control of the flow by quasi-local steps, down to a coupling of order one.
2. **Block mixing** (Lemma 4): a mixing condition on finite blocks at one fixed coupling.
3. **Continuum correlations** (Lemma 7, C1 to C3): uniform bounds, stability under refinement, and restoration of rotation invariance.
4. **Short distances** (Lemma 9): a non-perturbative error bound for the leading short-distance behaviour.

The numerical gap bound in the paper restates an assumed clustering rate in physical units. It is not an independent prediction.

## Files

| File | Content |
|---|---|
| `Yang_Mills_Conditional_Reduction.pdf` | The paper (22 pages) |
| `Yang_Mills_Conditional_Reduction.tex` | LaTeX source |
| `CITATION.cff` | Citation data |
| `LICENSE` | MIT License |

## Building the PDF

```
latexmk -pdf Yang_Mills_Conditional_Reduction.tex
```

A standard TeX Live installation is sufficient.

## Comments

Corrections are welcome, especially on Lemmas 4 and 5, which carry the main argument. Please open an issue.

## License

MIT License. See `LICENSE`.
