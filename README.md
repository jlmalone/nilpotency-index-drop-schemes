# Nilpotency-index drop schemes

This repository contains a research note proving a universality theorem for
nilpotency-index drops in linear matrix pencils.

For a field $F$, an ordered tuple $A=(A_1,\ldots,A_s)$ of matrices, and

$$
L_A(x)=x_1A_1+\cdots+x_sA_s,
$$

let $Z_D(A)\subseteq\mathbf P_F^{s-1}$ be the projective scheme cut out by
the entries of $L_A(x)^D$. The main theorem constructs, for every closed
subscheme $X\subseteq\mathbf P_F^{s-1}$, a simultaneously strictly
triangular tuple satisfying

$$
A_jA_i=0\quad(j>i),
\qquad
A_iA_j\ne0\quad(i<j),
$$

such that $Z_D(A)=X$ scheme-theoretically. Every word of length $D+1$
vanishes, and $L_A(x)^D$ has only one potentially nonzero column. Thus its
rank is at most one, while the nilpotency index of $L_A(c)$ is $D+1$ away
from $X$ and at most $D$ on $X$.

The proof is constructive. Labeled paths with one common source realize a
finite homogeneous system in one column of $L_A(x)^D$, and degree
equalization preserves its projective scheme. Three-dimensional witness blocks
impose every permitted nonzero product without changing the $D$-th power.

## Research status

The theorem and proof are complete in the manuscript. The novelty assessment
is a documented literature screen, not a certification. The closest unresolved
comparison is the full text of Causa and Re's 2008 paper on homogeneous
nilpotent matrices. Hille's 2015 scheme-universality construction for quiver
Grassmannians is a substantive conceptual precursor. Independent review by
specialists in linear algebra and algebraic geometry remains required before
submission.

## Contents

- [Publication handoff](PUBLICATION_HANDOFF.md): current truth, exact next
  sequence, stopping rules, venue path, and prioritized research upgrades.
- [Manuscript](paper/nilpotency_index_drop_schemes.tex): self-contained
  theorem, proof, comparison, and limitations.
- [Novelty review](NOVELTY_REVIEW.md): closest-known-result comparison, exact
  novelty claim, and search risks.
- [Adversarial checks](ADVERSARIAL_CHECKS.md): edge cases and attempted
  falsifications.
- [Independent review protocol](verification/INDEPENDENT_REVIEW.md): exact
  mathematical and typesetting verification gates.
- [Draft arXiv metadata](submission/arxiv_metadata.md): preprint metadata.

## Build

A standard LaTeX installation should build the manuscript with:

    latexmk -pdf -interaction=nonstopmode -halt-on-error \
      paper/nilpotency_index_drop_schemes.tex

This checkout was prepared under resource-constrained mode. No LaTeX build or
executable verification was run. Static checks cover repository cleanliness,
whitespace, internal file references, and consistency between the theorem and
the review packet. The commands in the
[independent review protocol](verification/INDEPENDENT_REVIEW.md) are the
remaining execution gate.

## Scope

The construction is existential and deliberately nonminimal. It does not
classify possible drop schemes at fixed matrix size, optimize the realization
dimension, or establish the literature claim independently of expert review.

## License

The manuscript and supporting notes are available under the Creative Commons
Attribution 4.0 International license. See [LICENSE.md](LICENSE.md).
