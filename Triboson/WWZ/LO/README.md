Cards for the `p p > w+ w- z` process in the `sm` model at leading order, split by the number of charged leptons, jets and neutrinos in the final state, with a `NoHiggs/` mirror that vetoes the Higgs boson in the core process.

## Notes:

- `WWZ.mg5` is the inclusive sample. It is generated without decay chains, so every decay channel of the two W bosons and of the Z boson stays open, and the decays in that card are performed by Pythia8 at the shower level, which means that the spin correlations between the bosons and their decay products are not retained, while decaying the bosons with MadSpin is possible as well. The explicit decay chains used in the exclusive cards are a cleaner approach to the problem, since the final state is fixed at generation and the sample already corresponds to the requested channel.

- The remaining nine cards each fix one final state. The name gives the multiplicities of charged leptons, jets and neutrinos, and the neutrino count includes the neutrinos produced in the W decays, so `WWZ_4L_2nu` stands for two leptonically decaying W bosons and a Z boson decaying to a lepton pair. A final state without charged leptons carries an explicit `0L` field, as in `WWZ_0L_6j` for the fully hadronic case and `WWZ_0L_4j_2nu` for two hadronically decaying W bosons and an invisibly decaying Z boson, while the jet and neutrino fields are left out when they vanish.

- The final state is neutral, so `generate p p > w+ w- z` already contains both W charges and no `add process` is needed for that reason. Three cards nevertheless carry a second `add process`, because there the charge conjugate assignment of the decay chain leads to a different list of final state particles with the same multiplicities, as in `WWZ_3L_2j_1nu`, where either W boson can supply the charged lepton.

- In a decay chain identical particles all receive the specification written for them, so one `w+ > l+ vl` decays both W bosons leptonically while two specifications written for the two copies bind one to each copy. Each card therefore states one decay per boson explicitly, because a mismatch between the number of specifications and the number of copies silently applies the union of the channels to every copy.

- The photon contributions are neglected and both the on-shell and the off-shell contributions of the W and Z bosons are included.

- The `NoHiggs/` folder holds a copy of these cards in which the generation command carries the `/ h` veto, so diagrams with an intermediate Higgs boson are rejected. Those cards should be used when the Higgs boson effects are to be considered separately, for instance in a Higgs search where the Higgs boson enters only through the signal channels such as `g g > h` or vector boson fusion production and the triboson sample stands for the irreducible background.

- Gluon induced `w+ w- z` production is present at one loop. Two incoming gluons couple only to a closed quark loop, and the neutral final state allows the two W bosons and the Z boson to attach to that loop, so the channel exists and is simply not part of the leading order quark sample generated here. It is not covered by the published triboson calculations either, which treat the quark induced channel, so no quark to gluon ratio is quoted.

- The quark induced channel is known at next-to-leading order in QCD. [arXiv:1307.7403](https://arxiv.org/abs/1307.7403) reports corrections that roughly double the leading order rate for $p p \to W^+ W^- Z$ at 14 TeV, which is the size of correction to be expected when the sample is used for a rate estimate.
