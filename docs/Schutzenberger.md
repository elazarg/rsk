# Modified Schützenberger subsystem

> **Provenance.** This document and the implementation it describes were
> produced primarily by Claude (Anthropic) and Codex (OpenAI), under the
> direction of Elazar Gershuni, without significant independent human proof
> review or human implementation.

Status: intrinsic operation complete; compatibility with endpoint duality is
proved conditionally on the exact Burge matrix-rotation/cell-peel law. The
unconditional matrix law is open.

This subsystem formalizes the Schützenberger assertion in Remark 4.5 of
Gurevich–Lapid. It is optional relative to the paper's main theorem: the theorem
uses the RSK/MW/socle engine already present in the core `Multisegment` import,
while the Schützenberger sentence is not used later in the paper.

## Public entry point

Import `Multisegment.Schutzenberger` for the complete subsystem. The core
`Multisegment` root deliberately does not import it.

The source layout is:

- `InvertedBK.lean`: intrinsic adjacent-value Bender–Knuth toggles, validity,
  involutivity, content exchange, and separated commutation; no braid relation
  is asserted, and the counterexample showing that the adjacent braid relation
  fails is `invertedBK_adjacent_braid_counterexample` in `Multisegment/Tests.lean`;
- `Basic.lean`: the fixed high-anchored triangular word on a symmetric integer
  alphabet, its value action, content negation, and involutivity;
- `TableauContent.lean` and `Content.lean`: occurrence-preserving endpoint and
  transformed-content identities;
- `RSKInverse.lean` and `Oracle.lean`: an independent executable transport on
  the exact RSK range that pins conventions but is intentionally not counted
  as an intrinsic proof; the oracle's proof theorems avoid `native_decide`,
  while its three named executable convention snapshots live in
  `Multisegment/Tests.lean`;
- `Compatibility.lean`: the exact paper-facing conditional theorem.

Matrix switches, block words, suffix freezing, cell peel, and rotation
synthesis live in `Multisegment/Burge/`, because they are statements about the
Burge growth matrix rather than definitions of the tableau involution.

## Completed theorem interface

The canonical operation `modifiedSchutzenberger` is executable and involutive,
and negates the full content multiset with multiplicity. The pair operation
`schutzenbergerSwap` transforms both tableaux and swaps `P` and `Q`.

Endpoint matrices encode duality as anti-transposition, and the canonical Burge
boundary pair is proved equal to recursive `tableauPairRSK`. Consequently
`Multisegment/Schutzenberger/Compatibility.lean` proves:

```text
tableauPairRSK (dualMultisegment m) =
  schutzenbergerSwap (tableauPairRSK m)
```

from either `BurgeBKMatrixRotationLaw` or the equivalent
`BurgeReverseBlockCellPeelLaw`. Endpoint bounds, scan orientation, and the
`P`/`Q` convention are therefore established; the unconditional matrix theorem
is absent.

## Open dependency

The matrix-rotation law is equivalent to the weighted interior cell-peel law.
The proof reduces its interval-diamond component to the two
Burge–Greene gates and separately exposes the interior suffix-local seam. See
[BurgeGreene.md](BurgeGreene.md) for the authoritative gate
inventory.

The exact-range oracle must not be used to discharge this dependency: it is a
transport of endpoint duality through RSK injectivity and would make the desired
intrinsic symmetry circular.

## Relation to the paper

Closing this subsystem would complete the Schützenberger sentence of Remark
4.5 and support the phrase “complete main-body combinatorics.” It would not add
a premise or conclusion used by Theorem 1.1, strengthen the `LMSocle` trust
boundary, or formalize representation-theoretic statements. The sharp-duality
companion in Remark 4.5 is already unconditional in `MW/SharpDuality.lean`.

## Verification

Use:

```text
lake build Multisegment.Schutzenberger
lake build
```
