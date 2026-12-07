Cards for the six lepton final state of the triple gauge boson processes `W-W+W+` and `W+W-W-` in the
[SM_Loop_VPolar](https://arxiv.org/abs/2401.17365) model, split by the polarisation of the three
intermediate `W` bosons.

## Notes:

- Cards are grouped by polarisation in `LLL/`, `LLT/`, `LTT/` and `TTT/`, each holding the same `qqWWW_3e`, `qqWWW_3mu`, `qqWWW_2e1mu` and `qqWWW_3L` scripts.

- The channels are the three electron final state `e+ e+ e- ve ve ve~`, the three muon final state `mu+ mu+ mu- vm vm vm~`, the mixed state `e+ e- mu+ ve ve~ vm` and the flavour inclusive state `l+ l+ l- vl vl vl~`. The charge of the three charged leptons is fixed to one unit and tau channels are not included.

- The polarisation partners of the `W` boson are separate fields of the model, `WX+`, `W0+`, `WT+` and `WA+`. MadGraph rewrites those names to the lowercase `w+`, `w0+`, `wt+` and `wa+` on import, and that is the spelling used in the cards. A single entry in the forbidden list removes both charges, since the veto is applied to the absolute particle identifier.

- The fully longitudinal and the fully transverse sets use `/ a w+ wt+ wa+` and `/ a w+ w0+ wa+`, which keep the `w0+` and the `wt+` lines respectively.

- The two mixed sets need a count of polarised lines, `/ a w+ wa+ w0+>=2 wt+>=1` for `LLT` and `/ a w+ wa+ w0+>=1 wt+>=2` for `LTT`. With three boson lines these constraints leave exactly two longitudinal and one transverse, or one longitudinal and two transverse. The `>=` veto syntax is supported only with the patch of [PR #497](https://github.com/mg5amcnlo/mg5amcnlo/pull/497) applied on top of MadGraph5_aMC@NLO v3.8.1.

- The `Inclusive/` cards replace that veto by `/ a w0+ wt+ wa+`, which removes the three polarisation partners and keeps the physical `w+` field, so the resulting sample is the unpolarized reference against which the polarized sets are compared.

- The coupling orders of these cards are `QCD<=0 QED<=8`. A triple gauge vertex carries `QED=2` in this model, so the leading order of a three `W` amplitude with one quark line and three leptonic decays is eight, and the bound of four used in the four lepton `qqZZ` cards would leave no diagram.

- The `Interference/` directory is reserved for the interference sets and is empty for the present.

- The `me_frame` of the cards is `[3,4,5,6,7,8]`, the rest frame of the six final state leptons, which coincides with the `WWW` centre of mass frame in which the polarisation basis of [arXiv:2603.02917](https://arxiv.org/abs/2603.02917) is defined.

- The diagram sets of the four polarised groups sit in `<set>/Diagrams/all_diagrams_qqWWW_<set>.pdf`. They are drawn from the single partonic channel `u d~ > W- W+ W+` with the polarisation fields fixed by name rather than by the veto, which gives 35 diagrams for `LLL` and for `TTT` and 96 for each mixed set, where the transverse boson may sit on either of the two same sign `W` lines. The decays are not drawn, only the production of the three polarised gauge bosons.

- The requirement `m(W+W-) > 130` GeV of Eq. (3.2) of [arXiv:2603.02917](https://arxiv.org/abs/2603.02917) is not imposed at generation level. A three `W` final state carries no unique `W+W-` pairing, so that cut belongs to the analysis rather than to the card.

- The samples are generated with massless leptons and vanish at the level of the lepton Yukawa couplings.