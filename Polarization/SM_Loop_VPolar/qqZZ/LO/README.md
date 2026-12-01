Cards for the `p p > e- e+ mu- mu+` process in the [SM_Loop_VPolar](https://arxiv.org/abs/2401.17365) model, split by the
polarization of the intermediate Z bosons.

## Notes:

- Cards are grouped by polarization in `LL/`, `LT/`, `TT/` and `Inclusive/`, each holding the same `qqZZ_2e2mu`, `qqZZ_4e`, `qqZZ_4mu` and `qqZZ_4L` scripts, while the tighter-analysis versions of those four live in `<set>/SpecialCuts1/`.

- The `LT` scripts select the transverse/longitudinal mixture with `/ a z z0>=1 zt>=1 za`. The `/ z0>=1 zt>=1` veto syntax is supported only with the patch of [PR #497](https://github.com/mg5amcnlo/mg5amcnlo/pull/497) applied on top of MadGraph5_aMC@NLO v3.8.1, and it may become available in the upcoming v3.8.2 release, in which case the patch will no longer be required.

- The `LL` and `TT` cards use the plain `/ a z ... za` veto and do not rely on that PR.

- The `Inclusive/` cards replace that veto by `/ a za z0 zt`, which removes the auxiliary `za`, the longitudinal `z0` and the transverse `zt` components and keeps the physical unpolarized `z` boson, so the resulting sample is the unpolarized reference against which the polarized sets are compared.

- The `Interference/` directory is reserved for the interference sets and is empty for the present.

- The `SpecialCuts1/` cards add the four-lepton selection of Eq. (12) of [arXiv:2401.17365](https://arxiv.org/abs/2401.17365), namely `mmnl 220` (`m4l > 220` GeV), the `50 < m_ll^SF < 115` GeV window and the lepton thresholds `ptl1min`, `ptl2min`, `ptl3min` and `ptl4min` set to 20, 15, 10 and 5 GeV, together with `no_parton_cut` and `dynamical_scale_choice 3`, which fixes the scale to `HT/2`.
