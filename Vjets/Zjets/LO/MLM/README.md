The neutral current vector boson plus jets sample, generated as `p p > l+ l-` with up to three additional partons and merged with MLM, organized by the parton multiplicity of the merged sample.

## Notes:

- The cards sit flat inside `MLM/01j`, `MLM/012j` and `MLM/0123j`, one card per lepton pair, with no nesting below the jet folder
- The QCD order is opened one step per additional parton, so `01j` carries `QCD=0` and `QCD=1` while `0123j` reaches `QCD=3`
- Jets follow the five flavour definition, gluon and the four light quarks plus the bottom quark
- There is no zero jet folder, since the zero jet slice of this sample is the Drell Yan process and lives under `DrellYan`
- The tau pair is additionally split by decay handling, the leptonic variant also providing a card with the decay evaluated at matrix element level
- `all_diagrams_qqZ_ll_01j.pdf` and `all_diagrams_qqZ_ll_012j.pdf` in the matching `Diagrams` folders hold the diagrams of the multiplicities contained in each folder, and the three jet folder carries no diagram set
