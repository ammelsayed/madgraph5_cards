Cards for the `p p > w+ w+ w-` and `p p > w- w- w+` processes in the `sm` model at leading order, split by the number of charged leptons, jets and neutrinos in the final state, with a `NoHiggs/` mirror that vetoes the Higgs boson in the core process.

## Notes:

- `WWW.mg5` is the inclusive sample. It is generated without decay chains, so every decay channel of the three W bosons stays open and, since the hadronic branching fraction dominates, the sample consists mostly of six-jet events. The decays in that card are then performed by Pythia8 at the shower level, which means that the spin correlations between the bosons and their decay products are not retained, while decaying the bosons with MadSpin is possible as well. The explicit decay chains used in the exclusive cards are a cleaner approach to the problem, since the final state is fixed at generation and the sample already corresponds to the requested channel.

- The remaining four cards each fix one final state. The name gives the multiplicities of charged leptons, jets and neutrinos, and the neutrino count includes the neutrinos produced in the leptonic W decays, so `WWW_3L_3nu` stands for three leptonically decaying W bosons. A final state without charged leptons carries an explicit `0L` field, as in `WWW_0L_6j` for the fully hadronic case, while the jet and neutrino fields are left out when they vanish.

- Each card generates both charge states, since `p p > w+ w+ w-` and `p p > w- w- w+` are different processes with the same multiplicity content, and a sample of triple W production needs both.

- In a decay chain identical particles all receive the specification written for them, so one `w+ > l+ vl` decays both W bosons of that charge leptonically while two specifications written for the two copies bind one to each copy. Each card therefore states one decay per boson explicitly, because a mismatch between the number of specifications and the number of copies silently applies the union of the channels to every copy.

- The photon contributions are neglected and both the on-shell and the off-shell contributions of the W bosons are included.

- The `NoHiggs/` folder holds a copy of these cards in which the generation command carries the `/ h` veto, so diagrams with an intermediate Higgs boson are rejected. Those cards should be used when the Higgs boson effects are to be considered separately, for instance in a Higgs search where the Higgs boson enters only through the signal channels such as `g g > h` or vector boson fusion production and the triboson sample stands for the irreducible background.

- Gluon induced `w+ w+ w-` production is absent rather than merely small. Two incoming gluons couple only to a closed quark loop, every external electroweak boson has to attach to that loop, and charge conservation then forces the total charge of the final state to vanish, which a triple W final state with charge $\pm 1$ does not satisfy, so this channel receives no contribution.

- The quark induced channel is known at next-to-leading order in QCD, see [arXiv:0804.0350](https://arxiv.org/abs/0804.0350), which treats the triple gauge boson final states together with the corresponding virtual corrections.
