# Burge–Greene research subsystem

> **Provenance.** This document and the implementation it describes were
> produced primarily by Claude (Anthropic) and Codex (OpenAI), under the
> direction of Elazar Gershuni, without significant independent human proof
> review or human implementation.

Status: weighted row standardization is proved; two proof-discovery gates are
open.

This document describes the optional formal-combinatorics subsystem behind the
unproved intrinsic Schützenberger compatibility in Remark 4.5. It is not on the
proof path of the paper's main theorem. The stable core formalization is
imported by `Multisegment`; this subsystem is imported separately by
`Multisegment.BurgeGreene`.

## Scope

The subsystem studies weighted finite matrices under the vertical/vertical
Burge growth rule. Its intended terminal results are:

- Greene's theorem for the Burge rule at every chain budget;
- the row-window tropical octahedron exchange;
- the complete row-interval diamond and reversed row/column sweeps;
- the interior southeast-suffix local rule needed by the cell-peel theorem.

## Entry points and layout

- `Multisegment.Burge` exposes the reusable matrix, growth-diagram, Burge-rule,
  inverse, boundary-tableau, suffix, and endpoint-RSK correctness foundations.
- `Multisegment.Greene` exposes the weighted southeast-chain statistics,
  transpose and carrier theory, and the row-window split program.
- `Multisegment.BurgeGreene` imports the optional proof subsystem, including
  interval sweeps and the two-axis seam.
- `Multisegment/Burge/` contains Burge dynamics and the interval/rotation
  consumers.
- `Multisegment/Greene/` contains pure order-theoretic and carrier arguments.

None of these entry points is imported by the core `Multisegment` root. They
remain explicit roots of the Lake library so a normal `lake build` checks them.

## Proved results

The following are unconditional and axiom-clean:

- generic symmetric forward and reversible backward growth grids;
- the concrete Burge local rule, inverse, full-grid recovery, boundary-pair
  realization, and endpoint-RSK correctness;
- the width-zero and unit-width interval diamonds;
- `RowWindowSplitLaw`, proving the superadditive half of the octahedron law by
  weighted-rank parity coloring;
- transpose invariance and the exact Greene maximum recurrence after adjoining
  one column;
- weighted row standardization: the Burge growth grid is the threshold-shape
  field of dual insertion on the canonical occurrence word;
- the full `BurgeStandardizationShapeLaw`, `BurgeGreeneLaw`, and
  `BurgeGreeneColumnUpdateLaw`;
- Burge–Greene for one-row, one-column, and two-column matrices, together with
  the zero/one-previous-column update cases;
- the relaxed upper split, critical-component first arm, saturated-core
  barrier, the supporting maximum-family splice lemmas, and the canonical
  Greene--Kleitman family meet/join (including fixed-core constrained
  maximum-family closure);
- row/column boundary transport for partial reverse block sweeps.

Several tempting proof strategies are regression-refuted: a single down-set
phase flip, restriction to maximum-cardinality sharp-inner families (not just
an arbitrary maximum), a scalar northwest potential, and even the proposed
reduction to the demand-two core gap alone cannot select the required upper
split.

## Exact open gates

There are two proof-discovery obligations:

1. `UpperCriticalComponentReachBottomSecondArmLaw` in
   `Multisegment/Greene/UpperSplitFlip.lean`, or a direct proof of
   `RowWindowUpperSplitLaw`/`GreeneOctahedronLaw`. The saturated-core barrier
   proves the necessary one-level demand-two-core gap, but that gap is not
   sufficient. `not_coreGapBoundarySecondArmLaw` gives a certified `6×6`,
   `s=2` counterexample to the proposed pure-core-gap strengthening. The
   component proof must therefore retain and use the weighted-rank
   reachability data.
2. `BurgeSuffixLocalRule` in
   `Multisegment/Burge/SuffixReverse.lean`, or an alternative direct corner
   proof: identify the interior suffix-shape field. The existing row and column
   boundary laws do not determine interior grid vertices.

The dependency chain is:

```text
UpperCriticalComponentReachBottomSecondArmLaw
  → RowWindowUpperSplitLaw → GreeneOctahedronLaw
                                      │
BurgeGreeneLaw (proved) ──────────────┴─→ interval diamond

interval diamond + BurgeSuffixLocalRule
  → cell peel → matrix rotation → Schützenberger compatibility
```

The first block and the tail `cell peel → matrix rotation → Schützenberger
compatibility` are proved reductions in Lean (`Burge/RotationSynthesis.lean`,
`Schutzenberger/Compatibility.lean`); the step
`interval diamond + BurgeSuffixLocalRule → cell peel` is the intended
classical route and is not yet formalized. The conditional compatibility
theorems hypothesize `BurgeReverseBlockCellPeelLaw` (equivalently
`BurgeBKMatrixRotationLaw`) directly, and `BurgeSuffixLocalRule` currently
has no formal consumers, so closing the two named gates would still leave
that reduction to formalize before the compatibility theorems discharge.

## Literature routes

The sources below give proof routes for the two open gates and for the proved
standardization law. Verify each exact statement against the paper before
building on it: the sources use
Cartesian orientations, so a vertical-flip/conjugation dictionary relates
their chain conventions to this project's strictly-southeast chains.

1. `GreeneOctahedronLaw`. The full octahedron identity, with the
   exact `(s, s)`/`(s−1, s+1)` two-arm maximum, is Theorem 2 of
   Danilov–Koshevoy, *The octahedron recurrence and RSK-correspondence*
   (arXiv:math/0703414), stated for maximum-weight non-intersecting path
   families with arbitrary real weights; its published proof is only the
   sentence "tropicalization of Theorem 1". Two detailed routes:

   - **Greene–Kleitman leveled meet/join.** Britz–Fomin, *Finite posets and
     Ferrers shapes* (arXiv:math/9912126), Lemma 9.7/Corollary 9.8: a
     level-indexed meet/join of two maximum antichain families with exact
     per-level union/intersection conservation, valid at mixed budgets.
     The local construction, canonical-level disjointness, total
     conservation, and fixed-core constrained closure are formalized in
     `FamilyLattice.lean`. Their Theorem 9.5 (Fomin 1978) is an augmenting
     comparability path for maximum **chain** families; using it here
     requires the paper's chain/antichain duality and orthogonality bridge,
     so it is not itself the missing upper exchange theorem. Moreover, the
     maximum-family regressions rule out a direct adaptation confined to
     maximum antichain families, while `not_coreGapBoundarySecondArmLaw` rules
     out the stronger claim that the core gap alone supplies any split witness.
     The lattice remains useful infrastructure for a shape/duality proof, but
     a component-level proof must use the critical reachability hypotheses.
   - **Tropicalized Desnanot–Jacobi.** Express `greeneMaxRows` as a
     tropical minor of a padded planar path matrix
     (Lindström–Gessel–Viennot), rearrange Desnanot–Jacobi
     subtraction-free, and use that equal polynomials with nonnegative
     coefficients have equal `(max, +)` evaluations. This proves both
     halves at once and bypasses the split laws, at the cost of
     formalizing LGV (absent from Mathlib) and the window/budget padding
     dictionary. Cf. Speyer–Williams (arXiv:math/0312297) and Noumi–Yamada
     (arXiv:math-ph/0203030).

   Hopkins (arXiv:2510.22082) proves the local recurrence but explicitly
   defers the Greene identification to Danilov–Koshevoy.

2. `BurgeGreeneColumnUpdateLaw` (**proved**). The terminal
   `BurgeGreeneLaw` is published in exactly the weighted form: Krattenthaler,
   *Growth diagrams, and
   increasing and decreasing chains in fillings of Ferrers shapes*
   (arXiv:math/0510676), Theorem 12 — his "dual RSK′" is the Burge
   correspondence; restated as Theorem 3.4 of Rubey (arXiv:math/0604140),
   whose §3.3.2 has the most precise standardization description. The
   published proof is a standardization/blow-up reduction (entry `m`
   becomes `m` unit cells in a fixed diagonal order) to the classical 0-1
   Greene theorem at growth-diagram corners. The formal proof uses a certified
   decreasing row carrier and threshold-shape growth grid in
   `MatrixStandardization.lean` and `Standardization.lean`. Van Leeuwen, EJC
   12 #R10, §3.2 relates the carrier scan to iterated unit steps; his rule is
   Krattenthaler's (F4) and this project's scan. Sage's
   `sage.combinat.growth.RuleBurge` implements (F4)/(B4) as an independent
   oracle; the arXiv version of (B4 2) has a known typo (ρ should be λ).

3. `BurgeSuffixLocalRule`. A proof appears in van Leeuwen, *Double crystals
   of binary and integral matrices* (EJC 13
   #R86, arXiv:math/0605420), Theorem 4.2.2 and §4.4 — for ℕ-matrices the
   suffix-submatrix shape family is a doubly reversed growth diagram for
   the Burge shape datum (his algorithms (40)/(41)); §4.5 derives the
   Schützenberger involution. The proof runs through his double-crystal
   operations, and he states explicitly that he found no attractive
   purely-local argument. Routes: formalize the double-crystal
   layer; or generalize the cube induction of van Leeuwen, *An elementary
   approach* (EJC 3(2) #R15, 1996), Theorem 4.1.1 from permutations to
   weighted Burge; or the global insertion fallback of Pak–Vallejo
   (arXiv:math/0408171), Proposition 8 plus the §6.4 RSK–Burge bridge —
   the precise citation for the documented external-classical-symmetry
   fallback.

Gurevich (arXiv:2110.11381, §7.3) gives a module-theoretic restatement with
its closure conjecture open. The sources listed here do not prove the exact
combinatorial Schützenberger sentence of Remark 4.5. For the upper exchange,
the literature supports the full tropical identity but not the false core-gap
strengthening; every listed suffix-local route requires additional
infrastructure.

## Verification

Use:

```text
lake build Multisegment.BurgeGreene
lake build
```

Ground multiset-valued checks belong in the test root and must use
`native_decide`.
