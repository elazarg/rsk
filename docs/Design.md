# Formalization Design: RSK for Multisegments

**Source:** M. Gurevich and E. Lapid, *Robinson–Schensted–Knuth
correspondence in the representation theory of the general linear group over
a non-archimedean local field*, Represent. Theory **25** (2021), 644–678
([journal article](https://doi.org/10.1090/ert/578),
[arXiv preprint](https://arxiv.org/abs/1902.09180)).

**Target:** Lean 4.32.0 with the Mathlib revision pinned in
`lake-manifest.json`.

> **Provenance.** This document and the implementation it describes were
> produced primarily by Claude (Anthropic) and Codex (OpenAI), under the
> direction of Elazar Gershuni, without significant independent human proof
> review or human implementation.

This document records durable architecture, the trust boundary, representation
and API rationale, and scope contracts. `README.md` owns the module map,
paper-coverage summary, and open-obligation inventory. This document is not a
proof-development journal or a status authority. For declaration-level truth,
inspect the `Multisegment/` tree and build it.

---

## 1. Objective and defensible completeness claim

The project mechanizes the finite combinatorics behind the paper's modified
RSK correspondence for multisegments. The most accurate short description is:

> A complete mechanization of the combinatorial engine underlying
> Gurevich–Lapid's multisegment RSK construction and main theorem.

This is narrower and more defensible than “the combinatorial aspect of RSK,”
which could imply a general classical-RSK library, all Schensted–Greene theory,
or Appendix A.

The paper has two sharply separated layers:

1. **Finite combinatorics:** segments, multisegments, depth, the highest-ladder
   map `K`, RSK, permissible ladder pairs, the inverse `K'`, the
   Mœglin–Waldspurger algorithm, Proposition 3.3, Corollary 3.4, enhanced
   multisegments, and the tableau/order constructions.
2. **Representation theory:** smooth representations of `GL_n(F)`, ordered
   parabolic induction, socles, the Zelevinsky classification, and
   representation isomorphisms.

Layer 1 is formalized without project axioms. The implemented Z/right-socle
part of the main theorem consumes Layer 2 only through the `LMSocle` interface
for Proposition 4.2 and its empty base case. The project does **not** claim to
formalize smooth p-adic representation theory, the dual L-side, or the paper's
verbatim representation statements.

This proof-theoretic statement concerns the publication-facing library
theorems. Named ground regressions live only in `Multisegment.Tests` and use
`native_decide`; those checks additionally trust Lean's native compiler and
are not included in the kernel-level axiom claim.

`README.md` states theorem-family coverage and open obligations. The
“combinatorial engine underlying the main theorem” claim includes the finite
combinatorics consumed by the implemented Z/right-socle theorem. It does not
include the optional Schützenberger compatibility theorem, a Mathlib tableau
adapter, the dual L-side, or a representation layer. Do not replace it with the
broader phrase “complete main-body combinatorics.”

## 2. Architecture and trust boundary

```text
┌───────────────────────────────────────────────────────────────┐
│ Optional representation layer — not implemented               │
│ GL_n(F), induction, actual socles, representation isomorphism │
└────────────────────────────────▲──────────────────────────────┘
                                 │ would realize
┌────────────────────────────────┴──────────────────────────────┐
│ LMSocle interface                                             │
│ Proposition 4.2 recursion + empty identity base case          │
│ Theorems quantify over every implementation of this interface │
└────────────────────────────────▲──────────────────────────────┘
                                 │ consumes
┌────────────────────────────────┴──────────────────────────────┐
│ Combinatorial core                                            │
│ Segment, depth, K/K', RSK, MW, permissibility, commutation,   │
│ enhanced algorithms, tableaux, orders, width specification    │
└───────────────────────────────────────────────────────────────┘
```

The boundary is deliberate:

- do not add axioms below `LMSocle`;
- do not describe an interface theorem as a theorem about actual
  representations;
- do not encode representation isomorphism as equality in a free commutative
  monoid of factors;
- standard axioms inherited from Mathlib, such as quotient soundness and
  classical choice in proofs, are not project-specific assumptions.

## 3. Core design and API decisions

### D1. Segments

```lean
structure Segment where
  b : ℤ
  e : ℤ
  le : b ≤ e
```

The project uses endpoint-defined relations and operations:

- `x ≪ y` means `x.b < y.b ∧ x.e < y.e`;
- `x ⊆ y` means `y.b ≤ x.b ∧ x.e ≤ y.e`;
- `Segment.segLe` sorts by increasing `b`, with decreasing `e` on a `b` tie;
- shift, beheading, endpoint duality, and length are explicit endpoint
  constructions.

Keep `Segment` in the project namespace because Mathlib already uses
`segment` for convex geometry.

### D2. Multisegments are multisets

```lean
abbrev Multisegment := Multiset Segment
```

This matches the paper's free commutative monoid and preserves
multiplicities. Indexed families modulo reindexing would introduce setoid and
enumeration-invariance obligations throughout the development, so they are
not used.

Multiplicity is semantically important even where a value-level relation is
support-determined. In particular, width counts distinct occurrences, so
neither `dedup` nor `toFinset` may be used in its carrier.

### D3. Canonical computation and certified arbitrary enumeration

Algorithms use a canonical sorted list, but occurrence-sensitive proofs must
not be forced through it.

```lean
structure EnumOf (m : Multiset Segment) where
  xs   : List Segment
  perm : (xs : Multiset Segment) = m
```

The two complementary layers are:

- `canonicalFiberEnum m k`, used by executable algorithms and positional
  proofs;
- `EnumOf m` and occurrence positions, used when equal values must remain
  distinguishable or a proof needs a bespoke enumeration.

`K_eq_of_admissible` proves that the canonical implementation agrees with
every admissible depth-fiber enumeration. This theorem is the license for
canonical computation; it is not a reason to erase the arbitrary-enumeration
layer.

### D4. Ladders are standard-form chain lists

```lean
def IsLadderList (L : List Segment) : Prop :=
  L.IsChain (fun x y => y ≪ x)

structure Ladder where
  toList : List Segment
  ne     : toList ≠ []
  chain  : IsLadderList toList
```

The list order is the paper's standard form, and list position agrees with
depth. `K` returns an unbundled list; `K_ladderObj m hm` packages it only
where a `Ladder` argument is required.

### D5. Depth is executable longest-path recursion

`depth m Δ` is the length of the longest `≪`-chain starting at `Δ`. Its
mathematical definition is well-founded recursion on the cardinality of
`Δ`'s successor set: successor sets strictly shrink along `≪`.

This avoids both unsuitable alternatives:

- `Set.chainHeight` is noncomputable and `ℕ∞`-valued;
- fuel as the mathematical definition would pollute every theorem with
  “fuel is large enough” hypotheses.

Because the implementation is recursive rather than declarative, the code
also proves a realizing-chain theorem and a universal chain-length bound.
Multiplicity is irrelevant to `depth`, but not to the ambient algorithms.

### D6. `K`, `RSK`, and `MW` are totalized

The algorithms use explicit junk values at empty input:

```lean
K 0 = ([], 0)
RSK 0 = []
```

`MW` has the analogous empty convention. Correctness theorems carry the
necessary nonempty hypotheses. Totalization keeps helper definitions
composable and confines empty-case bookkeeping to proofs.

`K_card_lt` is the termination theorem for RSK. The public executable RSK
result is a list of row lists; downstream views bundle rows as ladders and
tableaux.

### D7. Executable and literal domination/permissibility

`Dominates` and `Permissible` use the paper's explicit depth and chain-window
criteria. `FinitePermissible` searches a finite canonical candidate space,
yielding a decision procedure.

`DominationSpec.lean` separately defines occurrence-sensitive, literal
ladder-submultisegment specifications and proves equivalence with the
executable predicates. Preserve both APIs: one is suited to computation, the
other is the fidelity bridge to the paper.

### D8. `K'` is domain-disciplined

The inverse construction uses the paper's `g`, `f`, cyclic permutation, and
endpoint recombination. It takes an explicit proof
`hperm : Permissible l m`; it must not look like an inverse on arbitrary
pairs.

Both round trips are proved:

```lean
K' (K_ladderObj m hm) (K m).2 (K_mem_perm hm) = m
K (K' l m hperm) = (l.toList, m)
```

This supports `KEquivPermissible`, `K_injective`, `RSK_injective`, and
`RSK_mem_L`. The paper's “easy to see” inverse claim is a major proof
obligation and is fully proved.

### D9. MW and its inverse

The leading-chain algorithm is canonical. Its inverse is the reflected form
of Lapid–Mínguez's explicit greedy reconstruction, adapted to this paper's
opposite endpoint convention. `MW_injective` is proved from the inverse.

Endpoint duality and the reverse MW construction live in `MW/Dual.lean`.
`MW/SharpDuality.lean` proves the branch-sensitive local diamond and derives
both `reverseMWSharp m = mwSharp m` and commutation of `mwSharp` with endpoint
duality. General involutivity of `m ↦ m#` is not used by this proof and remains
outside the implemented axiom-free core. In particular, do not strengthen the
unequal-star dagger square to an unconditional theorem: it is false on an
equal-star three-segment regression. The equal-star proof instead uses
equality of the forward and reverse dagger remainders.

### D10. Proposition 3.3 has two complementary proof layers

The downstream Corollary 3.4 equations are clean multiset equalities. Their
proof may stay value/multiset-level.

The published Proposition 3.3(3), however, names a permutation of
occurrences and special indices. `MW/CommuteIndexed.lean` therefore keeps
literal occurrence identity through the fiber surgery using
`FiberOccurrence`, exact labeled splice formulas, and `prop33Tau`.

Do not merge these into one abstraction:

- the direct multiset proof is the clean downstream proof of Corollary 3.4;
- the indexed proof is the faithful proof of the stronger published
  statement.

### D11. `LMSocle` uses a zero-safe hypothesis

The Proposition 4.2 interface states its first clause using

```lean
∀ Δ ∈ m, l.min ≤ Δ.b
```

rather than only `l.min ≤ Multisegment.min m`. The elementwise form is
vacuously true at `m = 0` and, for nonempty `m`, is equivalent to the
minimum-based form. The theorem
`forall_b_ge_iff_zero_or_le_min` records the exact relationship.

This avoids an artificial `m = 0` disjunct in every consumer while preserving
the paper's nonempty meaning.

### D12. Enhanced multisegments are a separate layer

Ordinary `Segment` retains `b ≤ e`. Enhanced segments allow the dummy case
`b = e + 1`. The enhanced development is separate because ordinary proofs
silently use genuine nonemptiness, and the paper itself changes Lemma 3.1(2)
in the enhanced setting.

The enhanced algorithms, commutation theorem, Theorem 5.1's Z/right-socle
equation, and corrected Lemmas 5.4–5.5 are implemented. Proposition 5.3 has
the narrower scope contract in §7.

### D13. Positional fiber facts are a first-class interface

Many `K` and Lemma 2.6 proofs need positions, not a general occurrence
equivalence. The reusable positional API includes:

- canonical-fiber pairwise containment and adjacency;
- head/last extremal endpoint facts;
- `shiftedAt` endpoint formulas;
- `ladderEntry` endpoint formulas;
- preservation of lower fibers when removing the top fiber.

Use this interface when a proof is canonically positional. Use `EnumOf` when
the statement itself is occurrence-sensitive or needs a noncanonical
enumeration.

### D14. Lemma 3.1 uses a value-level role split

The MW step distinguishes occurrences by their role:

- survivors lie in `m - (mwChain m : Multiset Segment)`;
- chopped occurrences lie in `mwChain m`.

Depth itself is support-determined, so the theorem can remain value-level
once the two roles are explicit. A duplicated segment value may inhabit both
roles; the corresponding conclusions concern different target values.

### D15. Literal fiber surgery remains occurrence-indexed

The value-level formulation of Lemma 3.1 does not eliminate the need for
occurrence identity in Proposition 3.3(3). The specialized indexed
development proves source coverage, target-label `Nodup`, the permutation,
all published fixed/special-index clauses, and the pointwise derived-value
identity.

### D16. Width counts weak containment chains of occurrences

`Width.lean` defines an executable maximum over weak containment chains and
proves its exact multiset and `EnumOf` specifications. Equal duplicate
segments count separately, as required by Remark 4.4.

The load-bearing recurrence is proved in `WidthRecurrence.lean`:

```lean
theorem multisegmentWidth_K_snd {m : Multiset Segment} (hm : m ≠ 0) :
  multisegmentWidth m = multisegmentWidth (K m).2 + 1
```

`WidthTransport.lean` and `WidthDrop.lean` prove the two occurrence-level
chain transports, including duplicate-safe normalization and collision
control. `WidthRecurrence.lean` combines them and derives the unconditional
RSK row-count theorem and its tableau-shape corollary. It also derives that
endpoint duality preserves this row count. `Schutzenberger/TableauContent.lean` separately
identifies both tableau contents with the source endpoint multisets.

## 4. Repository boundaries

`README.md` owns the module map and paper-coverage summary. Three architectural
rules belong here:

- `Multisegment` is the stable paper-facing root and does not import the
  optional Burge–Greene or Schützenberger theories.
- The optional entry points are normal Lake roots, so `lake build` checks them.
- The folder split does not create separate namespaces; declarations remain in
  namespace `Multisegment`.

## 5. Coverage authority

Use `README.md` for theorem-family coverage and the open-obligation dependency
chain. Verify individual declarations against the source tree. The subsystem
inventories live in `docs/BurgeGreene.md` and
`docs/Schutzenberger.md`; proof-development chronology belongs only in
their dedicated ledger files.

`Theorems.lean` (repository root, alongside `Multisegment.lean`) is a
self-contained audit surface: one restated declaration per
Lemma/Proposition/Corollary/Remark/Theorem, giving the exact statement inline
and delegating its proof to the real declaration. Because Lean checks the
delegated proof against the restated type, it cannot silently drift from the
source statement; it adds no content and is not itself a coverage authority.
Pure-definition entries (`LMSocle`, `multisegmentWidth`,
`YoungDiagramDominates`, `MultisegmentRSKLE`, …) are intentionally absent —
restating a definition's type does not capture its content the way
restating a theorem's statement does, so those are left to a future
definitions-only companion file and are referenced by name instead. Lemma
5.4(2a)'s entry inlines the `private` anchor helper (`minEndAnchor` in
`Enhanced/Standard.lean`) into its restated conclusion, since the helper's
name is not visible outside that file; the delegated proof still checks
because privacy hides the name, not the definitional unfolding.
It is a separate Lake root (parallel to `Multisegment.Tests`) so it does not
create an import cycle with the `Multisegment` aggregate root it depends on.

## 6. Optional-work boundaries

The Burge–Greene and Schützenberger subsystems are not prerequisites of the
paper's main theorem. A Mathlib tableau adapter is a separate interoperability
project. A representation layer requires its own trust-and-scope review and
must not be added merely to make the project title sound.

## 7. Proposition 5.3 scope contract

This section is the canonical meaning of the Proposition 5.3 names in the
code.

1. `LanglandsDummyCondition` is the published journal part (2) numerical
   condition for a nonempty genuine part: at each relevant boundary, the
   dummy drop pays for genuine segment occurrences active at the next
   integer. The zero case is handled separately.
2. `LanglandsUniformDummyCondition` is the stronger arXiv-v1 condition using
   the total genuine cardinality at every boundary.
   `LanglandsUniformDummyCondition.toPublished` is proved; the converse is
   false.
3. `langlandsRowDecomposition_of_uniformSlope` proves the free row-factor
   multiset equality only under the stronger uniform condition. The
   commutative product theorem derived from it is intentionally not labeled
   as the published journal conclusion.
4. The named regressions
   `exists_langlandsDummyCondition_not_uniform`,
   `exists_langlandsDummyCondition_not_preserved_by_enhancedK`, and
   `exists_langlandsDummyCondition_not_rowDecomposition` establish the exact
   limitations of the journal hypothesis at factor level.
5. These regressions do not refute Proposition 5.3(2). The published
   conclusion is an isomorphism of ordered induced representations, not
   equality of a freely recorded multiset of factors. That conclusion cannot
   be stated faithfully without a representation layer.

Two durable fixtures explain the distinction:

- `{[0,0], [2,2], δ₀, δ₁}` satisfies the journal condition but not the
  uniform condition.
- Genuine part `{[0,4], [2,2], [3,3], [4,4]}` with dummy multiplicities
  `7, 6, 4, 2` at `0, 1, 2, 3` satisfies the journal inequalities, but the
  condition is not preserved by one `enhancedK` step and the free
  row-factor decomposition fails.

## 8. Source fidelity and known paper discrepancies

- The published PDF is the source of truth for statements. The arXiv-v1
  LaTeX is useful for proof text but differs in Proposition 5.3(2) and other
  boundary details.
- Text extraction from the PDF drops mathematical operator glyphs. Inspect
  rendered pages before trusting an exact formula.
- Published Lemma 5.5(3) has a boundary-term error. On the singleton
  enhanced input `{[5,5]}`, literal enhanced reverse conjugation creates
  `δ₄` while the `enhancedK` remainder is empty. The code proves the corrected
  `standardReverseMWDagger` equation and retains both regression checks.
- Proposition 4.2 is imported only through `LMSocle`; its representation-
  theoretic proof is not reproduced.
- General involutivity of `m ↦ m#` is an external hard theorem and is not
  silently assumed.

## 9. Staging, verification, and engineering gates

The optional-work boundary is in §6; `README.md` owns the open-obligation
chain. Operationally, each new milestone or experimental module must pass the
following gates. The core is executable by design, so use that fact before
investing in a hard proof.

1. Cross-validate proposed identities on bounded multisegments, including
   repeated values and empty/singleton boundaries.
2. Use `native_decide`, not kernel `decide`, for ground terms containing
   `Multiset`; quotient reduction makes `decide` unreliable here.
3. Prove and compile one declaration at a time.
4. Fix all enabled linter warnings.
5. Finish with `lake build`; for a new experimental module, also build that
   module explicitly before adding it to the root import.
6. Keep production regressions finite and named. Large exploratory searches
   belong in throwaway scratch files, not the default test target.

High-value retained tests include the paper's RSK/K examples, MW inverse
round trips with multiplicity, ordinary and enhanced commutation,
domination/permissibility, Remark 2.5 non-surjectivity, Remark 3.2's
counterexample, the Lemma 5.5 boundary correction, Proposition 5.3 scope
regressions, and tableau image/order fixtures.

## 10. Warnings and refuted shortcuts

These are retained because they prevent plausible but incorrect proof plans.

### Occurrence identity

- Do not deduplicate a containment chain or a carrier used by width.
- Do not infer that canonical enumeration eliminates the need for `EnumOf`.
- Equal derived values may correspond to different fiber positions. Any
  equal-depth endpoint transport that depends on local order must
  canonicalize ties. In the depth-0 fiber
  `[[0,2], [0,1], [1,1]]`, both derived positions have value `[0,1]`;
  reversing their occurrence order invalidates the naive left-source/right-
  source sandwich dichotomy.

### Width recurrence

- Width is not the maximum depth-fiber cardinality:
  `{[0,0], [0,1], [0,2], [1,2]}` has width `3`, while its two relevant
  depth fibers have cardinality `2`.
- `KFull` does not preserve width:
  `{[0,2], [1,1]}` has width `2`, while its full cyclically shifted image has
  width `1`.
- Choosing every left source and only the last right source is not a valid
  global lift. For
  `{[0,1], [0,1], [1,1], [1,2]}`, the nested derived chain
  `[0,1] ⊇ [1,1]` produces incompatible consecutive left sources.
- A single “left sources then right sources” switch is also insufficient;
  fiber depths along a nested derived chain need not be unimodal. Global
  bridge choices or an alternating-path construction are required.
- Rephrasing the proof as LNIS/patience sorting is a clean specification but
  does not remove the hard rank-fiber surgery. The pinned Mathlib has no
  finite Dilworth/Mirsky or maximum-matching/minimum-chain-cover theorem that
  makes the recurrence free; developing those frameworks is longer unless
  independently desired as library work.

### Enhanced Proposition 5.3

- Do not replace the journal active-segment count with the arXiv uniform
  cardinality count.
- Do not use the journal condition as the `enhancedK` induction
  invariant.
- Do not identify a representation isomorphism with equality of factor
  multisets. The named regressions in §7 rule out all three shortcuts.

### Recursion and sorting

- Do not redefine mathematical depth with fuel.
- `Multiset.sort` needs a genuine global total antisymmetric relation; “sort
  by one endpoint only” is not sufficient on `Segment`.
- Prefer list operations internally for ordered algorithms, then coerce back
  to `Multiset`.
- Do not execute the pinned Batteries `Vector.scanr`: its logical definition
  is correct, but its compiled fast path is off by one. The backward growth
  engine uses the propositionally equal reverse/`Vector.scanl`/reverse form
  and has native nonsquare round-trip regressions.

### Optional Burge–Greene and Schützenberger conventions

The matrix scan orientation, reversible-rule domains, Bender–Knuth word order,
and failed exchange strategies are subsystem-specific. Their warnings,
fixtures and stop conditions live in `docs/BurgeGreene.md` and
`docs/Schutzenberger.md` rather than in this core design document.

The load-bearing core warning is that the transported exact-range oracle is a
convention check, not an intrinsic proof of Schützenberger compatibility.

## 11. Explicitly out of scope and reusable-library opportunities

### Out of scope

- smooth representation theory of `GL_n(F)`;
- actual parabolic induction, socle functors, and representation isomorphism;
- the dual L-side of Theorems 4.3 and 5.1;
- general involutivity of the Zelevinsky involution;
- Conjectures 6.1–6.4 as representation-theoretic theorems;
- Proposition 6.5's DRS/invariant-theory application;
- Appendix A, whose proofs the paper itself defers.

Conjecture 6.2 cannot be expressed against the implemented right-ladder
`LMSocle.soc` operation: it places a ladder on the left and requires
additional representation structure.

### Reusable-library opportunities

- computable longest paths/heights in finite decidable DAGs;
- occurrence-certified list enumerations of multisets;
- finite-poset Dilworth/matching infrastructure, if developed for more than
  this one recurrence;
- an inverted-tableau equivalence with Mathlib tableau types;
- Young-diagram dominance/order utilities based on row-length prefix sums.

## 12. Declaration landmarks

```lean
-- §2
theorem depth_fiber_comparable ...
theorem K_ladder (hm : m ≠ 0) : IsLadderList (K m).1
theorem K_card_lt (hm : m ≠ 0) : (K m).2.card < m.card
def KEquivPermissible : NonzeroMultisegment ≃ PermissiblePair
theorem RSK_injective : Function.Injective RSK
theorem RSK_mem_L ...

-- §3
theorem MW_injective ...
-- Corollary 3.4:
-- K_fst_MW_fst_eq, MW_snd_K_snd_eq, MW_fst_K_snd_eq

-- §4, against LMSocle
theorem lmsocle_soc_K ...
theorem lmsocle_eq_K' ...
theorem lmsocle_fold_RSK ...
theorem lmsocle_unique ...

-- Remark 4.4, production API
def multisegmentWidth (m : Multiset Segment) : ℕ
theorem le_multisegmentWidth_iff_exists_distinct_indices ...
theorem multisegmentWidth_K_snd (hm : m ≠ 0) ...
theorem multisegmentWidth_eq_RSK_length ...
theorem multisegmentWidth_eq_tableauPairRSK_rowCount ...
```

## 13. Mathlib constraints for the pinned version

### 13.1 Relevant inventory

The pinned Mathlib provides `YoungDiagram`, a skeletal
`SemistandardYoungTableau`, `Multiset.sort`, and noncomputable
`Set.chainHeight`. It does not provide RSK/insertion, plactic or Knuth theory,
Greene's theorem, finite Dilworth/Mirsky, a maximum-matching chain-cover
theorem, Young-diagram dominance, or Bruhat order.

The project therefore:

- reuses `YoungDiagram` for shapes but defines its integer-valued inverted
  tableaux directly;
- implements the required diagram dominance/order in `Order.lean`;
- implements executable finite-DAG depth rather than using
  `Set.chainHeight`;
- treats a Mathlib tableau dictionary or general finite-poset library
  as an optional reusable contribution, not an existing dependency.
