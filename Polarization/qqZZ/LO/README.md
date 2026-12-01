Cards for the `p p > e- e+ mu- mu+` process in the [SM_Loop_VPolar](https://arxiv.org/abs/2401.17365) model, split by the
polarization of the intermediate Z bosons.

## Notes:

- Cards are grouped by polarization in `LL/`, `LT/` and `TT/`, each holding the same `qqZZ_2e2mu`, `qqZZ_4e`, `qqZZ_4mu` and `qqZZ_4L` scripts.

- The `LT` scripts select the transverse/longitudinal mixture with `/ a z z0>=1 zt>=1 za`. The `/ z0>=1 zt>=1` veto syntax is supported only with the patch of [PR #497](https://github.com/mg5amcnlo/mg5amcnlo/pull/497) applied on top of MadGraph5_aMC@NLO v3.8.1, and it may become available in the upcoming v3.8.2 release, in which case the patch will no longer be required.

- The `LL` and `TT` cards use the plain `/ a z ... za` veto and do not rely on that PR.
