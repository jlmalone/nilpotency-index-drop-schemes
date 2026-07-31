# Independent review protocol

The repository was prepared under resource-constrained mode. The manuscript
has received static inspection only. No command below has been run in this
checkout.

## Gate 1: proof reconstruction

Two reviewers should independently reconstruct the proof without relying on
the prose shortcuts.

### Linear algebra reviewer

- Expand `L(x)^D` using the stated composition convention.
- Verify the path lemma on three homogeneous polynomials sharing one source.
- Confirm directly that every column of `L^D` except the source column is zero.
- Check every product `A_j A_i` on source, intermediate, and sink vectors.
- Verify simultaneous strict triangularity with one common basis order.
- Confirm that direct sums preserve the word identities and drop ideal.
- Reconstruct every three-dimensional permitted-product witness.
- Check the coefficientwise-similarity corollary as an explicit block matrix
  permutation.

### Algebraic geometry reviewer

- Verify that the entry ideal is invariant under change of matrix basis.
- Check equality of the localized ideals on every `D_+(x_k)`.
- Check the argument for nonreduced and embedded closed subschemes.
- Verify the empty and full projective schemes.
- Confirm the field-extension and `K`-valued point statement.

Any failed item blocks submission.

## Gate 2: literature review

- Read the full text of Causa and Re (2008), especially the arbitrary-variable
  applications.
- Follow backward and forward citations for every work in `NOVELTY_REVIEW.md`.
- Search MathSciNet and zbMATH using `nilindex`, `homogeneous nilpotent
  morphism`, `Jordan degeneration locus`, and `linear space of nilpotents`.
- Ask specialists whether the theorem is an immediate reformulation of a
  standard quiver-representation construction.
- Record exact theorem numbers and page references for every closer precursor.

Any equivalent theorem requires rewriting or withdrawing the novelty claim.

## Gate 3: typesetting

From the repository root, run:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error \
  paper/nilpotency_index_drop_schemes.tex
```

Then inspect the PDF page by page for:

- overfull or underfull boxes;
- broken DOI links;
- theorem and equation numbering;
- orphaned headings or proof endings;
- abstract, keyword, and bibliography formatting;
- correct rendering of accents and mathematical symbols.

Clean generated files with:

```sh
latexmk -C paper/nilpotency_index_drop_schemes.tex
```

## Gate 4: optional symbolic transcription checks

An independent checker may implement the construction over small finite fields
and verify:

1. `L^D = sum_r q_r E_(v_r,u)` for random homogeneous systems;
2. every forbidden product is zero;
3. every requested permitted product is nonzero after witness augmentation;
4. all words of length `D+1` vanish;
5. the conic example has the displayed square and zero cube.

Such checks can detect transcription mistakes. They cannot replace the proof
or establish novelty.

## Gate 5: submission readiness

- Fill in author and contact metadata in the submission copy.
- Select a journal only after its current scope and formatting rules are
  checked from the official site.
- Reconcile the manuscript's novelty paragraph with the completed literature
  review.
- Confirm that the public repository and preprint licenses are compatible with
  the selected venue.
- Archive the exact submitted source and commit identifier.
