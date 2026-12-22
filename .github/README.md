# A quadratic system keeps exactly four limit cycles under small coefficient changes

[Alex Gerko’s Lean formalization](https://github.com/agerko1729/hilbert-16-quadratic/tree/6d37592575d94f88fe62dfdfc4c5bff25506a7fd)
includes a [modified version of Songling Shi’s quadratic system](../FourCycles/Shi.lean#L21-L30)
with four limit cycles. These are isolated closed orbits. Three surround
one equilibrium and the fourth surrounds another.

Plasma AI proved in Lean that **this system still has exactly four limit
cycles after any sufficiently small change to its 12 coefficients.** All 12
can vary at once, including both constant terms. The proof does not specify
how small the changes must be.

## How the proofs fit together

We proved that every sufficiently nearby system has
[at least four limit cycles](../FourCycles/ShiPersistence.lean#L48-L67).
[Theorem 1.1](../FourCycles/Main.lean#L35-L37) in Gerko’s Lean formalization
says every planar quadratic system has at most four.
We [apply that theorem directly in Lean](../FourCycles/ShiMaximal.lean#L14-L21)
to get exactly four.

Gerko [credits OpenAI Codex](../formalization.yaml#L112-L116) with developing
the original proof. We used Fractal, our multi-agent research system, to
develop the extension.

## Check the proof

The default build skips the extension. The `FourCycles.RationalModuli`
target checks all 15 new modules, including `ShiMaximal`. With Git and
[elan](https://github.com/leanprover/elan) installed, run these commands
from the repository root.

```sh
lake exe cache get
lake --rehash build +Challenge +Solution +FourCycles.RationalModuli
```

See the [project README](../README.md) for the original results, paper,
verification details and license.
