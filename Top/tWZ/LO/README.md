Associated single top plus W plus Z production, generated as `p p > t w- z` with the charge conjugate included and split by the multiplicity of the final state objects.

## Notes:

- `tWZ.mg5` is the inclusive card, `p p > t w- z QCD<=99 QED<=99` together with the conjugate process, and it carries no decay restriction
- Only the `t w- z` charge assignment exists at tree level, since `t w+ z` carries charge five thirds and no initial state of the proton reaches it, the conjugate `t~ w+ z` being generated separately
- The production is bottom initiated, so the five flavour definition of `p` that includes `b` is what makes the process non empty, and the quark antiquark channel returns nothing at tree level, which is the opposite of the situation in `tZq`
- Nine cards cover the multiplicities, from `tWZ_0L_5j_2nu` to `tWZ_4L_1j_2nu`
- The jet field counts the bottom quark of the top, so a hadronic top contributes three partons, a hadronic W two and a hadronic Z two
- The invisible Z decay into neutrinos is kept as a separate category, `z > vl vl~`, which fixes the two neutrino card `tWZ_0L_5j_2nu` and the four neutrino card `tWZ_2L_1j_4nu`
- Three cards collect two decay assignments under one name, `tWZ_1L_3j_3nu`, `tWZ_1L_5j_1nu` and `tWZ_3L_3j_1nu`, because the lepton may come from the top or from the W while the multiplicity of the final state stays the same
- `Diagrams/all_diagrams_bgtWZ.pdf` holds the bottom gluon set for the process and its conjugate, eight diagrams each