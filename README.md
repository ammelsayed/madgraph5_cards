MadGraph5_aMC@NLO process cards for the LHC samples of the diboson, triboson, vector boson plus jets, Drell Yan, single top and top pair, Higgs and polarization programmes, generated at a centre of mass energy of 13.6 TeV with Pythia8 for parton showering and Delphes for the detector response. Each process is given as a self contained `.mg5` card that fixes the model, the process, the multiplicity of the final state objects, the output and launch paths and the run settings.

## Notes:

- The repository is organised first by physics programme, `Diboson`, `Triboson`, `Vjets`, `DrellYan`, `Top`, `Higgs`, `Multijet` and `Polarization`, then by process, with an `LO` folder holding the cards and, where relevant, an `MLM` folder for multi jet merging and an `NLO` folder for the next to leading order samples.

- Cards are named `{Process}_{n}L_{n}j_{n}nu`, the lepton field counting the prompt charged leptons. A zero lepton card carries the `0L` field explicitly, while the jet or neutrino field is dropped when the final state has none of that object.

- Each process folder holds a `README.md` recording the physics choices, the multiplicity counting and, for the multi boson processes, the reason for separating the QCD from the electroweak amplitudes.

- `Diagrams` folders hold the merged `all_diagrams_*.pdf` written by `display diagrams`, drawn at production level and kept beside the cards as a record of the amplitude content.

- `Cards` holds the shared Pythia8 Tune A14 and Delphes ATLAS fat jet cards, and the process cards reach them through the relative path `./Cards/...`. MadGraph5_aMC@NLO is therefore started from the repository root, which is also what makes the `output` and `launch` lines resolve inside the repository rather than outside it.

- The standard model processes import `sm`, the loop induced ones import `loop_sm`, and the polarization sets import `SM_Loop_VPolar`, which has to be present in the model directory of the local installation.

- The parton distribution is NNPDF40_lo_as_01180 at `lhaid 331900` throughout, except the polarization sets, which use NNPDF40_nlo_as_01180 at `lhaid 331700`.

- The run settings are common across the cards, Pythia8 Tune A14, the ATLAS Delphes card with fat jets at 50 GeV, ten thousand events, and systematic uncertainties evaluated with the `systematics` module.

- `build` is reserved for a browser front end that will locate processes and their standard model backgrounds by the multiplicity of the final state objects, and `tests` for the checks that new cards run and that two cards do not overlap. Neither folder is populated at present, their own notes state the intended scope.