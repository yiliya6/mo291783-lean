# A Lean 4 counterexample to MathOverflow 291783

A connected metric space can have a clopen subset of its layered space that meets, but does not contain, the base. This answers [MathOverflow 291783](https://mathoverflow.net/questions/291783/limiting-halves-of-a-connected-space) in the negative. The formal theorem matches the mathematical content of the [Left to Solve target](https://lefttosolve.com/p/mo-291783).

The example adjoins a vertical ray to an oscillating curve. A continuous real function on the resulting layered space never vanishes and takes opposite signs at two base points. Its positive locus gives the required clopen set.

- [PROOF.txt](PROOF.txt): complete written proof.
- [MO291783.lean](MO291783.lean): self-contained formalization using Mathlib. The main theorem is `MO291783.counterexample`.
- [lean-check.txt](lean-check.txt): local check and axiom report. There is no `sorry`; the only axioms are `propext`, `Classical.choice`, and `Quot.sound`.

## Reproduce

With [elan](https://github.com/leanprover/elan) installed, run from this directory:

```sh
lake update
lake exe cache get
lake build
```

The toolchain and Mathlib revision are pinned in this repository.
