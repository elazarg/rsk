# RSK for Multisegments in Lean 4

A formalization of the combinatorics behind:

> Maxim Gurevich and Erez Lapid, *Robinson–Schensted–Knuth correspondence in the
> representation theory of the general linear group over a non-archimedean
> local field*, Represent. Theory **25** (2021), 644–678,
> [journal article (DOI 10.1090/ert/578)](https://doi.org/10.1090/ert/578),
> [arXiv:1902.09180](https://arxiv.org/abs/1902.09180).

**Summary.** The stable core (`Multisegment`) fully proves the combinatorial
engine behind the paper's main theorem: modified RSK and its inverse, the MW
involution and its commutation with RSK, Proposition 3.3/Corollary 3.4, the
`LMSocle`-parametric form of Theorem 4.3, and the enhanced §5 algorithms.
Everything in that core builds on nothing beyond Mathlib's own axioms
(`propext`, `Classical.choice`, `Quot.sound`) — see [Status](#status) for the
exact theorem list. A separate, optional research subsystem
(`Multisegment.Schutzenberger`) has two open combinatorial gates, tracked in
[Open obligations](#open-obligations).

This formalization was produced primarily by LLM agents and has not yet received significant independent human proof review.

## Status

The stable core is a complete mechanization of the combinatorial engine
underlying the paper's multisegment RSK construction and main theorem. It
includes:

- §2 through Proposition 2.4 and Lemma 2.6, with an executable inverse, the
  general RSK-image containment, and the exact saturated-image theorem of
  Remark 2.5;
- MW, its explicit inverse, Lemma 3.1, Proposition 3.3 and Corollary 3.4;
- the `LMSocle` interface and the Z/right-socle multisegment equations of
  Theorem 4.3;
- enhanced algorithms, the corresponding Theorem 5.1 equation, Lemmas
  5.4–5.5, and the precisely delimited combinatorial content around
  Proposition 5.3;
- inverted tableaux, executable orders, and Remark 4.4's duplicate-sensitive
  width/RSK row-count theorem;
- the branch-sensitive MW local diamond and both sharp-duality identities from
  Remark 4.5.

The paper's "easy to see" inverse claim in Proposition 2.4 is a major proof
obligation. The formalization proves both `K`/`K'` round trips, packages them
as `KEquivPermissible`, and derives `K_injective` and `RSK_injective`.

Representation theory itself is deliberately out of scope. The dual L-side,
actual parabolic induction and socle functors, and verbatim representation
isomorphisms remain outside the model. The implemented main theorem uses
representation theory only through `Multisegment.Socle.Interface.LMSocle`.

The Schützenberger sentence of Remark 4.5 (`Multisegment.Schutzenberger`) is
an optional research subsystem: its intrinsic tableau involution and exact
conditional compatibility theorem are complete, and weighted row
standardization proves the Burge scan/carrier law, but two proof-discovery
gates remain open. See [Open obligations](#open-obligations) for the gates
and their dependency chain.

The code and documentation are separated accordingly:

- `Multisegment` — stable paper-facing core;
- `Multisegment.Burge` — reusable Burge growth-diagram and endpoint-RSK
  foundations;
- `Multisegment.BurgeGreene` — optional weighted Greene/interval-diamond
  subsystem;
- `Multisegment.Schutzenberger` — intrinsic tableau operation, oracle, and
  conditional paper-facing theorem;
- `docs/Design.md` — durable architecture, trust boundary, and API rationale;
- `docs/BurgeGreene.md` — research gate inventory for the `BurgeGreene`
  subsystem;
- `docs/Schutzenberger.md` — public theorem interface and paper scope for the
  `Schutzenberger` subsystem.

`lake build` checks every public entry point and the separate executable
regression root. The publication-facing proof theorems introduce no project
axiom beyond the documented `LMSocle` interface and Mathlib's ordinary logical
baseline. Every result uses exactly  `propext`, `Classical.choice`, and `Quot.sound`.
This kernel-level claim deliberately excludes the named regression theorems in
`Multisegment.Tests`: they use `native_decide`, hence rely on Lean's native
compiler/code-generation trust hook and serve as executable ground checks.

## Open obligations

The optional Schützenberger subsystem has exactly two primitive gates:

- `UpperCriticalComponentReachBottomSecondArmLaw`, in
  `Multisegment/Greene/UpperSplitFlip.lean`, or a direct proof of
  `RowWindowUpperSplitLaw`/`GreeneOctahedronLaw`. The tempting pure core-gap
  reduction is false: `not_coreGapBoundarySecondArmLaw` is a certified
  `6×6`, `s = 2` counterexample. Any component proof must use the full
  weighted-rank reachability data, or the route must change to a direct
  octahedron argument.
- `BurgeSuffixLocalRule`, in `Multisegment/Burge/SuffixReverse.lean`, or an
  alternative direct corner proof. Existing row and column boundary laws do
  not determine interior vertices; van Leeuwen's published proof uses
  double-crystal machinery and explicitly reports no attractive purely local
  argument.

The dependency chain is:

```text
UpperCriticalComponentReachBottomSecondArmLaw
  → RowWindowUpperSplitLaw → GreeneOctahedronLaw
                                      │
BurgeGreeneLaw (proved) ──────────────┴─→ interval diamond

interval diamond + BurgeSuffixLocalRule
  → cell peel → matrix rotation → Schützenberger compatibility
```

In Lean, the first block and the tail `cell peel → matrix rotation →
Schützenberger compatibility` are proved reductions; the step
`interval diamond + BurgeSuffixLocalRule → cell peel` is the intended
classical route and is not yet formalized. The conditional compatibility
theorems hypothesize `BurgeReverseBlockCellPeelLaw` (equivalently
`BurgeBKMatrixRotationLaw`) directly; `BurgeSuffixLocalRule` currently has no
formal consumers.

The exact inventory and relevant literature routes are in
`docs/BurgeGreene.md`.

## The mathematical content

The paper constructs a modified RSK correspondence on Zelevinsky
*multisegments* (finite multisets of integer intervals), shows it commutes
with the classical Mœglin–Waldspurger involution (its main new combinatorial
input), and uses this to build new "standard modules" for smooth
representations of `GL_n` over a non-archimedean local field, realizing every
irreducible representation as a subrepresentation.

The formalization's central design decision: representation theory enters the
implemented Z/right-socle side of the paper's main theorem (Theorem 4.3) only
through one recursive interface (the Lapid–Mínguez socle recursion). That
interface is axiomatized as a structure (`LMSocle`). The implemented modified
RSK map, MW algorithm, Corollary 3.4, and the Z/right-socle multisegment form
of Theorem 4.3 for any `LMSocle` instance are machine-checked with no axioms
beyond Mathlib's own baseline (`propext`, `Classical.choice`, `Quot.sound`).
See `docs/Design.md` §1–§2 for the full scope boundary.

## Project structure

```text
Multisegment.lean                  stable paper-facing root
Theorems.lean                      paper-numbered theorem index (restated
                                   statements, delegated proofs, separate
                                   Lake root)
Multisegment/
  Segment.lean                     segment primitives and endpoint duality
  YoungDiagram.lean                row-length order and diagram utilities
  Basic.lean                       multisegments and totalized extrema
  Ladder.lean                      ladder lists and recognition
  Depth.lean, Enumeration.lean     depth/fibers and occurrence enumerations
  HighestLadder.lean               K and termination
  Domination*.lean                 executable/literal permissibility
  RSK.lean, Inverse.lean           RSK, K', Proposition 2.4, image containment
  Saturated.lean                   Remark 2.5 saturated RSK image
  Inductive.lean                   Lemma 2.6
  Tableaux.lean, Order.lean        tableaux and constructive §6 orders
  Width*.lean                      Remark 4.4
  MW/                              MW, inverse, commutation, sharp and duality
  Socle/                           LMSocle interface and Theorem 4.3 equations
  Enhanced/                        §5 algorithms and scoped Proposition 5.3
  Tests.lean                       production native_decide regressions

Multisegment/Burge.lean            Burge foundation entry point
Multisegment/Burge/                growth grids, local rule/inverse, endpoints,
                                   suffix/interval and rotation machinery

Multisegment/Greene.lean
Multisegment/BurgeGreene.lean      optional research entry points
Multisegment/Greene/               weighted chain, carrier and split theory

Multisegment/Schutzenberger.lean   optional Schützenberger entry point
Multisegment/Schutzenberger/       toggles, composite, contents, oracle and
                                   conditional compatibility

docs/Design.md                     core architecture and coverage
docs/BurgeGreene.md                subsystem status and gate inventory
docs/Schutzenberger.md             theorem interface and scope
```

The optional entry points are separate Lake roots. They are not re-exported by
`Multisegment`; a normal full build compiles them.

## Building

```bash
lake build
```

## Requirements

- **Lean**: 4.32.0
- **Mathlib**: pinned to the `v4.32.0` release tag

See `lean-toolchain` and `lake-manifest.json` for exact versions.

## References

- M. Gurevich and E. Lapid, *Robinson–Schensted–Knuth correspondence in the
  representation theory of the general linear group over a non-archimedean
  local field*, Represent. Theory **25** (2021), 644–678:
  [journal article](https://doi.org/10.1090/ert/578),
  [arXiv preprint](https://arxiv.org/abs/1902.09180).
- `docs/Design.md` — durable representation/API rationale, the trust boundary,
  scope and source-fidelity contracts, refuted shortcuts, declaration
  landmarks, and constraints imposed by the pinned Mathlib version.
- `docs/BurgeGreene.md` — status and gate inventory for the optional
  `BurgeGreene` subsystem (see [Open obligations](#open-obligations)).
- `docs/Schutzenberger.md` — the conditional theorem interface for the
  optional `Schutzenberger` subsystem.
- `docs/Errata.tex` — a self-contained write-up of the Lemma 5.5(3)
  boundary correction and the direct proof filling the paper's Proposition
  2.4 proof gap.
- `docs/Remarks.tex` — a self-contained mathematical note on discrepancies,
  complements, and detailed combinatorial consequences around §§2–3.
- `docs/Walkthrough.tex` — a self-contained mathematical and Lean-oriented
  walkthrough of the formalized constructions, proof architecture, and scope.
- `docs/Prop24Journal.md` — an internal working log of failed approaches and
  design pivots during the Proposition 2.4 proof development; status lives in
  the sections above, not here.

## License

Apache 2.0 License — see `LICENSE`.
