Cards for the `p p > w+ z z` and `p p > w- z z` processes in the `sm` model at leading order, split by the number of charged leptons, jets and neutrinos in the final state, with a `NoHiggs/` mirror that vetoes the Higgs boson in the core process.

## Notes:

- `WZZ.mg5` is the inclusive sample. It is generated without decay chains, so every decay channel of the W boson and of the two Z bosons stays open and, since the hadronic branching fraction dominates, the sample consists mostly of six-jet events. The decays in that card are then performed by Pythia8 at the shower level, which means that the spin correlations between the bosons and their decay products are not retained, and decaying the bosons with MadSpin instead is possible as well. The explicit decay chains used in the exclusive cards are a cleaner approach to the problem, since the final state is fixed at generation and the sample already corresponds to the requested channel.

- The remaining twelve cards each fix one final state. The name gives the multiplicities of charged leptons, jets and neutrinos, and the neutrino count includes the one produced in the W decay, so `WZZ_1L_5nu` stands for one charged lepton and five neutrinos with both Z bosons decaying invisibly. A final state without charged leptons carries an explicit `0L` field, as in `WZZ_0L_6j` for the fully hadronic case, while the jet and neutrino fields are left out when they vanish.

- Both W charges are generated inside the same card, through `generate p p > w+ z z` followed by `add process p p > w- z z`, since the multiplicity content of the final state is the same for either charge.

- In a decay chain identical particles all receive the specification written for them, so one `z > j j` decays both Z bosons hadronically while two specifications written for the two copies bind one to each copy. Each card therefore states one decay per Z boson explicitly, because a mismatch between the number of specifications and the number of copies silently applies the union of the channels to every copy.

- The photon contributions are neglected and both the on-shell and the off-shell contributions of the W and Z bosons are included.

- The `NoHiggs/` folder holds a copy of these cards in which the generation command carries the `/ h` veto, so diagrams with an intermediate Higgs boson are rejected. Those cards should be used when the Higgs boson effects are to be considered separately, for instance in a Higgs search where the Higgs boson enters only through the signal channels such as `g g > h` or vector boson fusion production and the triboson sample stands for the irreducible background.

- Gluon induced `w+ z z` production is absent rather than merely small. Two incoming gluons couple only to a closed quark loop, every external electroweak boson has to attach to that loop, and charge conservation then forces the total charge of the final state to vanish, so $W^\pm ZZ$ receives no contribution from this channel.

- The quark induced channel is known at next-to-leading order in QCD. [arXiv:0804.0350](https://arxiv.org/abs/0804.0350) gives a Born level cross section of about $20\ \mathrm{fb}$ for $p p \to W^+ Z Z$ at 14 TeV and a K factor close to two, which is the size of correction to be expected when the sample is used for a rate estimate.
