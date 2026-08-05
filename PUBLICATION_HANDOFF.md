# Publication handoff

Updated: 5 August 2026.

## Current truth

The public repository contains a complete candidate theorem and proof, a
documented novelty screen, adversarial proof checks, draft arXiv metadata, and
an independent-review protocol. The canonical branch is `master`.

The central claim is universality of rank-one nilpotency-index drop schemes
for reverse-zero matrix pencils. The strongest supporting consequence is that
corresponding coefficient matrices may be pairwise similar while their drop
schemes differ.

The package is review-ready. It is not submission-ready. Three mandatory gates
remain:

1. full-text and citation-chain novelty review;
2. independent proof reconstruction by linear algebra and algebraic geometry
   specialists;
3. a clean LaTeX build followed by rendered-page inspection.

Novelty, publication suitability, and proof correctness have not been
independently certified. No preprint or journal submission has been made from
this repository.

## Evidence map

- The [manuscript](paper/nilpotency_index_drop_schemes.tex) contains the formal
  definitions, theorem, construction, proof, examples, comparison, and
  limitations.
- The [novelty review](NOVELTY_REVIEW.md) records the search terminology,
  closest located results, exact novelty claim, and known risks.
- The [adversarial checks](ADVERSARIAL_CHECKS.md) isolate the proof's fragile
  points and explicitly reject unsupported strengthenings.
- The [independent-review protocol](verification/INDEPENDENT_REVIEW.md) gives
  the exact mathematical, literature, typesetting, and submission gates.
- The [draft arXiv metadata](submission/arxiv_metadata.md) contains a source
  abstract and proposed classification.

## Required sequence

### 1. Close the novelty risk

Obtain and read Causa and Re, *Homogeneous Nilpotent Matrices in Two
Variables* (2008), in full. Inspect its arbitrary-variable applications,
theorems, constructions, references, and citing literature. Perform the same
translation check against Hille's Beilinson-quiver construction.

Record theorem numbers and page references in `NOVELTY_REVIEW.md`. Search both
backward and forward citations using MathSciNet and zbMATH. The gate closes
only when a specialist can state why the manuscript's reverse-zero,
one-column, complete-permitted-product, and coefficientwise-similarity claims
are absent from or genuinely strengthen the closest work.

Stop submission work if an equivalent result is found. Revise the theorem and
positioning only if a mathematically distinct contribution survives.

### 2. Reconstruct the proof independently

Give the manuscript and `verification/INDEPENDENT_REVIEW.md` to two reviewers:

- a linear algebra reviewer for product orientation, path blocks, common
  triangularization, word nilpotence, witness blocks, and coefficientwise
  similarity;
- an algebraic geometry reviewer for localization, saturation, nonreduced
  schemes, field extensions, and the empty/full-scheme cases.

Each reviewer should return a written pass or a concrete counterexample. A
verbal impression is not enough. Any unresolved objection blocks submission.

### 3. Build and inspect the paper

After resource-constrained mode is lifted, run from the repository root:

    latexmk -pdf -interaction=nonstopmode -halt-on-error \
      paper/nilpotency_index_drop_schemes.tex

Resolve every LaTeX error and inspect every rendered page. Check line breaks,
theorem numbering, DOI links, accents, bibliography entries, and mathematical
symbols. The generated PDF remains untracked under the current `.gitignore`.

If an optional symbolic checker is added, treat it as a transcription aid. It
does not replace the proof or the specialist reviews.

### 4. Freeze a submission candidate

Once the first three gates pass:

1. update the manuscript's closest-known-result discussion with exact
   references;
2. fill author and contact metadata in the submission copy;
3. verify the selected venue's current scope, formatting rules, license, and
   source-package requirements from its official site;
4. reconcile the manuscript abstract with `submission/arxiv_metadata.md`;
5. commit and push the exact source;
6. tag the verified submission commit only after the source and PDF are final;
7. archive the submitted source, PDF, venue, date, and commit identifier.

No tag, release, arXiv upload, or journal submission should precede these
gates.

## Venue path

The Electronic Journal of Linear Algebra is the realistic first target for the
current concise structural note, subject to a fresh official-scope check. Linear
Algebra and its Applications becomes more plausible if the paper gains a
substantial minimal-dimension theorem or another structural strengthening.

If the novelty audit finds a close precursor but the reverse-zero and
similarity results remain distinct, shorten the paper around those constraints
and remove broad universality rhetoric. If the main theorem is already known,
do not submit it as new.

## Highest-value research upgrades

These are optional and should not delay the mandatory gates.

1. **Minimal realization dimension.** Prove lower bounds for the smallest
   matrix size realizing a given scheme. A bound tied to generator count,
   regularity, degree, or another scheme invariant would materially strengthen
   the paper.
2. **Path compression.** Determine when monomial paths can share prefixes or
   suffixes without creating cross-path terms or violating reverse-zero
   products. A sharp construction could replace the current private-path bound
   with an algebraic-branching-program complexity measure.
3. **Fixed exponent.** Characterize the schemes realizable for one prescribed
   value of `D`, especially `D=3`. The current theorem lets `D` grow with
   generator degree.
4. **Similarity constraints.** Determine whether the coordinate-point
   hypothesis in the coefficientwise-similarity corollary is sharp, and
   classify which projective incidence data is forced by individual
   coefficient similarity classes.
5. **Stronger multiplication laws.** Explore commuting or square-zero
   coefficient matrices only as new research questions. The present proof does
   not establish either strengthening.

The first item has the best chance of raising the venue ceiling. The second is
the most natural continuation of the present construction.

## Claims to preserve

- Equality of drop schemes is scheme-theoretic, not merely set-theoretic.
- The result works over an arbitrary field and after arbitrary field
  extension.
- Every word of length `D+1` vanishes.
- Forbidden products satisfy `A_j A_i = 0` for `j > i`.
- Every complementary off-diagonal product is nonzero.
- The decisive power has one potentially nonzero column and rank one off the
  prescribed scheme.
- Coefficientwise similarity is not simultaneous similarity of the tuples.

## Claims to avoid

- Do not state that novelty or publication is certified.
- Do not describe the path mechanism, degree equalization, or projective
  universality in other moduli settings as new.
- Do not claim minimal dimension, fixed-exponent universality, commutativity,
  square-zero coefficients, or identical multiplication tables.
- Do not treat numerical checks as proof.
- Do not submit while the closest full-text comparison or either independent
  proof review remains unresolved.

## Next session entrypoint

Begin with the full-text Causa-Re and Hille translation audit. If that passes,
obtain the two independent proof reviews. Only then lift the build gate and
prepare a submission candidate. The repository already contains the source and
checklists needed for each step.
