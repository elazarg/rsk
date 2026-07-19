# Journal: Proposition 2.4 (`K`'s inverse, `Multisegment/Inverse.lean`)

> **Provenance.** This development journal and the implementation it records
> were produced primarily by Claude (Anthropic) and Codex (OpenAI), under the
> direction of Elazar Gershuni, without significant independent human proof
> review or human implementation.

This document is the round-by-round history of proving
Proposition 2.4 (explicitly numbered in the journal version, though unlabeled
in the arXiv v1 source: `K` is a bijection onto permissible pairs `𝔄`, `RSK`
is injective, and its image lies in `Lads'`) — attempts,
refuted conjectures, strategic pivots, cross-validation results, and the
reasoning behind design choices made along the way.

## Summary of rounds 1–20

- **Item 1, `K_mem_perm`** (`K m ∈ 𝔄`): proved by building Corollary 2.3
  (`depth_K_snd_le_source`) from scratch — found to be a genuine
  prerequisite missing from the codebase — then assembling the `Dominates`
  half and the `≪`-chain-window half of `Permissible`.
- **`K'` cross-validation**: before any formal proof, a computable model of
  the paper's `g`/`f`/`σ`/`K'` construction was checked via `native_decide`
  against the real `K` on 8 hand-picked instances, all passing — strong
  evidence the construction (as read from the paper) was understood
  correctly before investing in a formal proof.
- **`K'` construction, staged over several rounds**: `g`/`f` (well-founded
  recursion on `≪`-predecessors, the mirror image of `Depth.lean`'s `depth`
  recursion), fiber (`Y_j = f⁻¹(j)`) comparability (found to be asserted by
  the paper with *zero* justification — not even an "easy to see" — and
  proved independently), fiber quantitative endpoint bounds, then `σ`/`K'`
  itself (built as an explicit reordered list, per this project's
  positional-over-abstract-index convention, D3/D13 in `docs/Design.md`),
  with the segment-validity obligation (`b(Δ_σ(i)) ≤ e(Δ_i)`) proved
  explicitly.
- **`K'_K`** (`K'(K m) = m`): proved. The paper's entire justification for
  this is "it is easy to see" — no proof to port.
- **`RSK_injective`/`K_injective`** (item 2): found to be *coupled* to
  `K'_K`/`K_K'` rather than independent (correcting `docs/Design.md`'s
  original complexity table); fell out cleanly once `K'_K` landed.
- **`K_K'`** (`K(K'(l,m)) = (l,m)`, the other round-trip direction — item 3's
  second half): the long fight. Two independent proof strategies (global
  witness-refinement across many rounds; inductive block-peeling on
  `l.toList.length` in a later round) converged on the *same* missing fact:
  a direct `≪`-comparison between raw members of two different
  reconstructed blocks. Several conjectured characterizations of this fact
  were proposed and refuted by `native_decide` before a correct one was
  found (an "extremal witness" conjecture, an "adjacent-block dichotomy,"
  a "ladder-chain spine" lead that reduced to the same refuted dichotomy).
  A brainstormed **shortest-path/triangle-inequality reframing of `f`**
  (treating `f`'s recursion as a Bellman-Ford-style distance function) is
  what finally broke it open: it reduced the crossing-witness conjecture to
  one clean inequality (`g l W < j1`), which was then closed for arbitrary
  block pairs, then for synthetic (interior/wrap-around) targets, then
  assembled through a chain-existence step and a final block-index
  induction into `fiber (K' l m hperm) j = sigmaShift l m hperm j`, and
  finally `K_K'` itself.
- **Along the way**: one infrastructure incident (a verification worktree
  cleanup accidentally deleted three shared Lean package dependencies —
  `Qq`, `batteries`, `Cli` — via a Windows junction-following bug in
  recursive delete; found and repaired by re-cloning at their pinned
  `lake-manifest.json` revisions), and one coordination lesson (a paused
  agent was mistakenly treated as terminated and replaced with a fresh one
  instead of being resumed with `SendMessage`, losing no work but wasting
  a round — corrected once caught).
- **Item 4, `RSK_mem_L`**: not started as of round 19; round 20 begins it,
  staged per the paper's own two-part proof (Part A: `(λ, l(m)) ∈ 𝔄`;
  Part B: `(λ, m') ∈ 𝔄`).

### Round 20: `RSK_mem_L` and Proposition 2.4 completion

- Added `PairwisePermissible`, represented by a bundled list of ladders whose
  underlying lists are the RSK rows and whose earlier/later pairs are all
  permissible.
- Proved `Permissible.K_snd`. Its core is
  `exists_source_chain_of_K_snd`, an explicit formalization of the paper's
  descending induction: a chain in the derived multisegment lifts to an
  equally long original chain with the endpoint inequalities needed to
  transport a permissibility window.
- Proved `Permissible.K_fst`. The proof first establishes that ladder index
  equals depth, then selects one of the two fiber occurrences supplying a
  highest-ladder entry's endpoints whose maximal compatible ladder position
  agrees with the combined entry. Indexed depth chains supply every required
  intermediate endpoint bound.
- Proved `RSK_mem_L` by strong induction through the strengthened theorem
  `exists_RSK_ladders_of_card`.
- Packaged the already-proved round trips as
  `KEquivPermissible : NonzeroMultisegment ≃ PermissiblePair`.

This closes the last mathematical and public-API gaps in Proposition 2.4.
