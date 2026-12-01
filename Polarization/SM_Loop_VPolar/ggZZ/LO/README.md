Cards for the loop-induced `g g > l- l+ l- l+` process in the [SM_Loop_VPolar](https://arxiv.org/abs/2401.17365) model, split by the polarization of the intermediate Z bosons.

## Notes:

- Cards are grouped by polarization in `LL/`, `LT/`, `TT/` and `Inclusive/`, each holding the same `ggZZ_2e2mu`, `ggZZ_4e`, `ggZZ_4mu` and `ggZZ_4L` scripts, while the tighter-analysis versions of those four live in `<set>/SpecialCuts1/`.

- The `LT` scripts select the transverse/longitudinal mixture with `/ a z z0>=1 zt>=1 za`. The `/ z0>=1 zt>=1` veto syntax is supported only with the patch of [PR #497](https://github.com/mg5amcnlo/mg5amcnlo/pull/497) applied on top of MadGraph5_aMC@NLO v3.8.1, and it may become available in the upcoming v3.8.2 release, in which case the patch will no longer be required.

- The `LL` and `TT` cards use the plain `/ a z ... za` veto and do not rely on that PR.

- The `Inclusive/` cards replace that veto by `/ a za z0 zt`, which removes the auxiliary `za`, the longitudinal `z0` and the transverse `zt` components and keeps the physical unpolarized `z` boson, so the resulting sample is the unpolarized reference against which the polarized sets are compared.

- The `Interference/` directory is reserved for the interference sets and is empty for the present.

- The cards outside `SpecialCuts1/` retain only the loose requirements `etal 2.7`, `drll 0.1` and `mmll 5.0`. These keep the leptons central and well separated and keep the dilepton system away from the collinear and degenerate regions, so that the four-lepton system, and therefore the `me_frame [3,4,5,6]` frame used to define the polarization, remains well defined and no lepton pair is merged or lost at the Delphes level.

- The tight requirements of the `SpecialCuts1/` cards, namely `mmnl 220` (`m4l > 220` GeV), the `50 < m_ll^SF < 115` GeV window and the lepton thresholds `ptl1min`, `ptl2min`, `ptl3min` and `ptl4min` set to 20, 15, 10 and 5 GeV, reproduce Eq. (12) of [arXiv:2401.17365](https://arxiv.org/abs/2401.17365), which follows the selection of the ATLAS and CMS `H -> ZZ -> 4l` analyses.

- The `SpecialCuts1/` scripts set `dynamical_scale_choice 3`, which corresponds to `HT/2`, half the scalar sum of the transverse masses, recomputed event by event rather than through the CKKW clustering default of `-1`. Combined with `--together=mur,muf,dyn`, this makes `mur` and `muf` follow the same `HT/2` choice in the scale systematics.
