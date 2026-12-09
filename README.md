**English** | [简体中文](README.zh-CN.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25000897.svg)](https://doi.org/10.5281/zenodo.25000897)

# AGI in Three Words: The Formal Definition of Intelligence and the Exchangeability of Reference Frames

**Yugui Yu** (YYG Strategy Lab)

Ninth paper of the [human-referential fitting theory](https://github.com/yuyuguilab/practice-fitting-theory) program. Definitions of AGI have long failed to converge, and the competing parties share one unexamined assumption: AGI is a single object, and the only problem is to find its correct definition. This paper gives up that assumption and deconstructs the abbreviation into nine questions that can be answered separately and can fail separately:

- **The three words and the nine layers** — intelligence is a capability concept, generality is a reference-frame concept, and the artificial is an artifact concept; together they raise nine questions (capability, reference frame, implementation, maintenance, epistemic, performance, normative, institutional, self-reference), while mind and subjecthood, autonomy levels, hardware substrates, and decompositions of cognitive ability are not layers.
- **The formal definition of intelligence (Proposition 1)** — intelligence is the capability characterization A(S, E) of a system relative to an environment class; its form does not depend on the content of any reference frame, and cultural relativism touches the content and the expression, not the form, and the place of knowledge in the capability characterization is stated layer by layer.
- **The declaration of the reference frame (Proposition 2)** — "general" is not a degree of intelligence but a coverage claim over a declared practice open set P, with a teacher-performance reference T as the standard of attainment; there are no reference-free measures of generality, only measures that leave their references unwritten. Seven current definitions are read layer by layer, the reading of generality as learning ability is answered, and the four operationalizations of generality are incompatible because they live on different layers.
- **Exchangeability (Proposition 3)** — reference frames are replaceable in form; what is preserved is the relational form of the layers, and what is not is their content, which each practice subject declares for itself. Thirteen types of inter-layer slides are catalogued (three inherited from *Four Concepts, Four Types*, one from *Fitting the Practice*, and nine added here).
- **The Earthbound value and its failure conditions** — the human-referential fitting theory declares the Earthbound value of the reference frame to be human practice, on two empirical and two normative grounds; the paper closes with the nine-question form an AGI declaration must take and five falsification clauses.

## Build

```bash
tectonic paper_zh.tex   # Chinese edition (Fandol fonts fetched on first run)
tectonic paper.tex      # English edition
```

Requires [tectonic](https://tectonic-typesetting.dev/). The first run downloads the CTAN bundle over the network; later builds work offline with `tectonic --only-cached`.

## Contents

- `paper_zh.tex` / `paper_zh.pdf` — Chinese
- `paper.tex` / `paper.pdf` — English
- `references.bib` — shared bibliography (47 entries, numbered by first citation in both editions)

## Cite

Yugui Yu. *AGI in Three Words: The Formal Definition of Intelligence and the Exchangeability of Reference Frames*. Zenodo, v1.0.0. doi:[10.5281/zenodo.25000897](https://doi.org/10.5281/zenodo.25000897) (concept DOI; resolves to the latest version)

```bibtex
@article{yu2026deconstruction,
  author  = {Yugui Yu},
  title   = {AGI in Three Words: The Formal Definition of Intelligence and the Exchangeability of Reference Frames},
  journal = {Zenodo},
  year    = {2026},
  version = {v1.0.0},
  doi     = {10.5281/zenodo.25000897},
  url     = {https://doi.org/10.5281/zenodo.25000897}
}
```

## License

CC BY 4.0. Author: Yugui Yu (YYG Strategy Lab).
