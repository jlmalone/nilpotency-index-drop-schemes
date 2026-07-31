# Novelty review

Search date: 31 July 2026.

## Assessment

No located source states the main universality theorem or the
coefficientwise-similarity corollary. This is a provisional search result, not
a certification of novelty. One especially close paper remains inaccessible
in full text and must be checked before submission.

## Claim units searched

The review separated the manuscript into independently falsifiable claims:

1. Every closed projective subscheme occurs as the scheme cut out by entries
   of one fixed power of a nilpotent linear matrix pencil.
2. Universality persists for simultaneously strictly triangular tuples with
   the identities `A_j A_i = 0` for `j > i`.
3. Every complementary off-diagonal product `A_i A_j`, `i < j`, may
   simultaneously be required to be nonzero.
4. The decisive power has only one potentially nonzero column, hence rank at
   most one at every parameter.
5. The construction realizes nonreduced scheme structure, not only the set of
   parameter values where a rank or Jordan type changes.
6. Two pencils can have pairwise similar coefficient matrices while realizing
   prescribed different drop schemes containing the coordinate points.

Search terminology included combinations of:

- nilpotent matrix pencil, nilindex locus, nilpotency-index stratum;
- homogeneous nilpotent matrix, degeneration locus, Jordan-type locus;
- linear space of nilpotent matrices, triangularizable nilpotent space;
- zero-product matrix space, one-sided annihilation;
- universal projective scheme, matrix-power entries, determinantal and
  degeneracy locus;
- algebraic branching program and quiver Grassmannian universality.

The screen used title, abstract, DOI, journal-metadata, arXiv, and citation-chain
searches. Search-engine absence is weak evidence; full-text mathematical review
is the remaining gate.

## Closest located results

| Work | Verified scope | Relationship to this manuscript |
|---|---|---|
| [Mathes, Omladič, and Radjavi, *Linear spaces of nilpotent matrices* (1991)](https://doi.org/10.1016/0024-3795(91)90335-T) | Triangularizability conditions, irreducible examples, a trace criterion, and dimension questions for nilpotent matrix spaces. | Direct background on nilpotent spaces. The abstract does not state scheme universality or parameterized index-drop loci. |
| [MacDonald, MacDougall, and Sweet, *On the dimension of linear spaces of nilpotent matrices* (2012)](https://doi.org/10.1016/j.laa.2011.10.028) | Dimension bounds involving nilindex, rank, and Jordan structure. | Closely related invariants, but a different question from prescribing a projective drop scheme. |
| [Causa and Re, *Homogeneous Nilpotent Matrices in Two Variables* (2008)](https://doi.org/10.1080/00927870701776839) | The accessible abstract describes nilpotent vector-bundle morphisms, analogues of Jordan form, degeneration behavior, and applications to arbitrary numbers of variables. | Highest novelty risk. The full text must be checked for an equivalent path construction or universality statement. |
| [Boij, Iarrobino, and Khatami, *Jordan type stratification of spaces of commuting nilpotent matrices* (2025)](https://doi.org/10.1016/j.laa.2025.01.039) | Equations for Jordan-type loci in a special commuting-nilpotent parameter space; certain loci are complete intersections. | Directly relevant stratification language. Its commuting setting is more restrictive and its universality behavior is different. |
| [Nisan, *Lower bounds for non-commutative computation* (1991)](https://doi.org/10.1145/103418.103462) | Algebraic branching programs and noncommutative computation. | Establishes that weighted path realization is a standard mechanism. The manuscript does not claim that mechanism as new. |
| [Reineke, *Every projective variety is a quiver Grassmannian* (2013)](https://doi.org/10.1007/s10468-012-9357-z) | Every projective variety is realized as a quiver Grassmannian. | Strongly analogous universality for a different representation-theoretic moduli object. |
| [Hille, *Moduli of Representations, Quiver Grassmannians, and Hilbert Schemes* (2015)](https://doi.org/10.48550/arXiv.1505.06008) | Every projective scheme is realized scheme-theoretically as a quiver Grassmannian and a module moduli space. Homogeneous equations are encoded by paths in a Beilinson quiver. | A substantive conceptual precursor to both scheme universality and path encoding. It does not state the reverse-zero matrix-pencil theorem or similarity corollary. |

## Exact novelty claim

Subject to independent full-text and expert review, the claimed new result is:

> Every closed projective subscheme over an arbitrary field is the
> scheme-theoretic nilpotency-index drop locus of a uniformly nilpotent,
> simultaneously strictly triangular linear matrix pencil satisfying
> `A_j A_i = 0` for `j > i`, even when all complementary off-diagonal products
> are required to be nonzero and the decisive power has rank at most one.

The further claimed consequence is that coefficientwise similarity classes do
not determine the drop scheme: prescribed different schemes containing the
coordinate points can be realized by tuples whose corresponding coefficient
matrices are similar.

The manuscript does not claim novelty for:

- representing a polynomial by weighted paths;
- multiplying homogeneous generators to a common degree;
- nilpotent or triangular matrix-space theory in general;
- Jordan-type or rank degeneracy loci in general;
- universality of quiver Grassmannians or other moduli constructions.

## Risks that could defeat novelty or significance

1. The full text of Causa and Re (2008) may contain an equivalent arbitrary-
   variable construction not visible in its abstract.
2. Older work may use `index of nilpotence`, `homogeneous endomorphism`, or
   `degeneration of Jordan form` rather than current search terminology.
3. Hille's Beilinson-quiver construction, or related quiver-representation
   work, may imply the theorem by a short unstated translation.
4. Referees may view the path lemma and projective degree equalization as too
   direct unless the reverse-zero constraint and similarity corollary are
   judged structurally meaningful.
5. The construction is large. A venue may require nontrivial lower bounds or a
   minimal-dimension problem to establish sufficient depth.
6. A referee may regard the one-column rank bound as a convenient encoding
   rather than an invariantly meaningful restriction.

## Submission positioning

The paper fits linear algebra journals that accept concise structural notes.
The strongest current positioning is a universality theorem for nilpotent
matrix pencils, supported by a same-coefficient-Jordan-data obstruction. The
Electronic Journal of Linear Algebra is a realistic first venue after expert
review. Linear Algebra and its Applications is plausible if the literature
check confirms novelty and the dimension question is strengthened.

## Required independent novelty review

Before submission:

1. obtain and read Causa and Re (2008) in full, including every cited work on
   degeneration behavior and arbitrary-variable applications;
2. run backward and forward citation searches from all seven works above;
3. ask a specialist in spaces of nilpotent matrices to translate the theorem
   into the terminology of homogeneous nilpotent morphisms;
4. ask an algebraic geometer to check whether the scheme-theoretic statement
   follows immediately from a known quiver-moduli universality theorem;
5. revise the closest-known-result section with any stronger precursor found.
