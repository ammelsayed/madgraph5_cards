Cards for the `p p > z z z` process in the `sm` model at leading order, split by the number of
charged leptons and by the decay channels of the three Z bosons.

## Notes:

- `ZZZ.mg5` is the inclusive sample. It is generated without decay chains, so all decay channels of the three Z bosons stay open and, since the hadronic branching fraction dominates, the sample consists mostly of six-jet events.

- In the inclusive card the decays are performed by Pythia8 at the shower level, which means that the spin correlations between the Z bosons and their decay products are not retained.

- Decaying the Z bosons with MadSpin is possible as well. The explicit decay chains used in the remaining cards are a cleaner approach to the problem, since the final state is fixed at generation and the sample already corresponds to the requested channel.

- The photon contributions are neglected and both the on-shell and the off-shell contributions of the Z bosons are included.

- The `NoHiggs/` folder holds a copy of these cards in which the generation command carries the `/ h` veto, so diagrams with an intermediate Higgs boson are rejected. Those cards should be used when the Higgs boson effects are to be considered separately, for instance in a Higgs search where the Higgs boson enters only through the signal channels such as `gg > h` or vector boson fusion production and the triboson sample stands for the irreducible background.
