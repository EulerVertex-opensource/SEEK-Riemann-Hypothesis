---
type: lemma
title: "Finite adelic action of the twisted Weil representation on a Schwartz–Bruhat name"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_apply, grh_on_hom_fin, grh_omega_name_on, grh_det_of_supported_on, grh_on_hom_snd_inv_mul_vec]
uses_definitions: [grh_supported_on, grh_pair_weil, grh_name, grh_space_char, grh_det_on_2, grh_mat_to_vec, grh_vec_to_mat, grh_aut_char, grh_chi_adelic, grh_weil_data, grh_space_2, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_name_on"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "89-96"
  statement_hash: "da80edb58827"
  proof_hash: "56282b168160"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`I,I'`$ be finite index sets with sign vectors $`s\colon I\to\{\pm1\}`$ and $`s'\colon I'\to\{\pm1\}`$. Write $`r=|I|`$ and $`r'=|I'|`$. Let $`A`$ be a subset of the finite places of $`E`$ with $`A\cap\overline A=\varnothing`$, where $`\overline A`$ is the set of conjugate places. Let $`\Psi\colon (I'\times I\to\mathbb A_{E,f})\to\mathbb C`$ be Schwartz–Bruhat above $`A`$. This means that $`\Psi`$ is locally constant, that $`\Psi(e_A X)=\Psi(X)`$ for every $`X`$, and that there is a compact set containing $`e_A X`$ whenever $`\Psi(X)\ne0`$. Here $`e_A`$ is the finite adele with component $`1`$ on $`A`$ and $`0`$ elsewhere, acting entrywise.

Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, with splitting character $`\upsilon`$. Let $`S`$ and $`T`$ be [Hermitian spaces with chosen adelic frames](../definitions/grh_space_2.md) for $`(E,I,s)`$ and $`(E,I',s')`$. The frames put their Gram matrices into the forms $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(s')`$ at every infinite place and the identity at the finite places. Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), indexed by $`I'\times I`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group $`U(1)(\mathbb A_E)`$, trivial on its rational points. For an idele $`d`$ and an integer $`k\ge0`$, write $`\chi_{a,k}(d)=a(d/\bar d)\upsilon(d)^{-k}`$ for the [twisted base change](../definitions/grh_space_char.md) of $`a`$, and define $`\chi_{b,k}`$ in the same way.

Take $`g\in G_f(E,I)`$ and $`h\in G_f(E,I')`$, where $`G_f(E,K)=\{u\in\mathrm{GL}_K(\mathbb A_{E,f})\mid u^*u=1\}`$ and $`u^*`$ denotes conjugate transpose. Assume that $`g`$ and $`h`$ have identity components at all finite places outside $`A\cup\overline A`$. Let $`D_g=\det_A g`$ and $`D_h=\det_A h`$, where $`\det_A u`$ is the [determinant idele supported](../definitions/grh_det_on_2.md) on $`A`$, with component $`\det u_w`$ at each $`w\in A`$ and component $`1`$ at every other place, including the infinite places. Write $`|d|_{\mathbb A}`$ for the idele norm and let $`\mathcal N_A(\Phi)`$ denote the continuous operator on the Weil model $`\mathcal S(V)`$ given by the [naming map](../definitions/grh_name.md). Identify vectors indexed by $`I'\times I`$ with matrices, and put $`\Psi_{g,h}(X)=\Psi(h^{-1}Xg)`$ under this identification.

Then for every $`f\in\mathcal S(V)`$, the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ of the pair $`S,T`$ satisfies

```math
\omega_{a,b}\bigl((1,g),(1,h)\bigr)\,\mathcal N_A(\Psi)f
=
\frac{\chi_{a,r}(D_h)}{\chi_{b,r'}(D_g)}
\frac{\bigl(\sqrt{|D_g|_{\mathbb A}}\bigr)^{r'}}{\bigl(\sqrt{|D_h|_{\mathbb A}}\bigr)^r}
\,\mathcal N_A(\Psi_{g,h})f.
```

The entries $`1`$ in the group element are the archimedean identities, and the coefficient acts by complex scalar multiplication.

## Proof

Set $`p=((1,g),(1,h))`$ and write $`\rho_{\mathrm{Hom}}(p)=(1,k)`$ by the [Hom action of finite inputs](grh_on_hom_fin.md). The action on the Hom space $`\rho_{\mathrm{Hom}}`$ acts on the matrix coordinates of $`V`$ by $`X\mapsto hXg^{-1}`$ at the finite adeles. Since the Hom action preserves support on $`A\cup\overline A`$, $`k`$ is supported on $`A\cup\overline A`$. Thus the [finite Weil action on a name supported at conjugate pairs](grh_omega_name_on.md) applies to $`V`$, $`\Psi`$ and $`k`$. The [inverse finite-adelic action on vectorized matrices](grh_on_hom_snd_inv_mul_vec.md) identifies the inverse action on vectors with the matrix substitution $`X\mapsto h^{-1}Xg`$. Writing $`D=\det_A k`$, we obtain

```math
\omega_V(1,k)\,\mathcal N_A(\Psi)f
=\overline{\chi_{\mathbb A}(D)}\,\mathcal N_A(\Psi_{g,h})f,
```

where $`\chi_{\mathbb A}`$ is the [normalized adelic splitting character](../definitions/grh_chi_adelic.md).

By [evaluation of the twisted Weil representation](grh_pair_weil_apply.md) and the definition of the determinant character, the twisted representation multiplies this result by $`a(\det_f h)b(\det_f g)^{-1}`$, where $`\det_f u`$ is the norm-one determinant of the adelic element $`(1,u)`$. The disjointness and support hypotheses allow the [determinant of a finite adelic unitary element supported on conjugate pairs](grh_det_of_supported_on.md) to be computed for both elements. It gives $`\det_f h=D_h/\overline{D_h}`$ and $`\det_f g=D_g/\overline{D_g}`$. Hence the scalar at this stage is

```math
\frac{a(D_h/\overline{D_h})}{b(D_g/\overline{D_g})}\,\overline{\chi_{\mathbb A}(D)}.
```

At each $`w\in A`$, the matrix of the action $`X\mapsto h_wXg_w^{-1}`$ in row–column coordinates is $`h_w\otimes(g_w^{-1})^{\mathsf T}`$, as in the Kronecker product homomorphism of unitary groups. Its entry with indices $`(i,j)`$ and $`(i',j')`$ is $`(h_w)_{ii'}(g_w^{-1})_{j'j}`$. By the determinant of a Kronecker product, the determinant is $`(\det h_w)^r(\det g_w)^{-r'}`$, since transposition preserves the determinant and inversion inverts it. By the definition of the determinant ideles, all three cut determinants are $`1`$ outside $`A`$. Comparing components gives the idele identity

```math
D\,D_g^{r'}=D_h^r.
```

Put $`q(d)=\sqrt{|d|_{\mathbb A}}`$. Positivity of the idele norm gives $`|d|_{\mathbb A}>0`$ for every idele, so $`q`$ is positive and multiplicative by multiplicativity of $`|\cdot|_{\mathbb A}`$ and the product rule for nonnegative square roots. By the definition of $`\chi_{\mathbb A}`$ and the fact that complex conjugation inverts a circle value,

```math
\overline{\chi_{\mathbb A}(D)}=\upsilon(D)^{-1}q(D)^{-1}.
```

Applying the multiplicative maps $`\upsilon`$ and $`q`$ to the idele identity gives

```math
\upsilon(D)^{-1}=\frac{\upsilon(D_h)^{-r}}{\upsilon(D_g)^{-r'}},
\qquad
q(D)^{-1}=\frac{q(D_g)^{r'}}{q(D_h)^r}.
```

Substitute these expressions into the scalar. The numerator character factors combine to give $`\chi_{a,r}(D_h)`$, and the denominator character factors combine to give $`\chi_{b,r'}(D_g)`$ by the definition of the twisted base change. This gives the asserted coefficient. Each character value lies on the unit circle and each square root is positive, so every division used in the calculation has a nonzero denominator.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L89-L96)

```lean
/-- For A ∩ Ā = ∅, Ψ Schwartz–Bruhat above A, and finite g, h supported on A ∪ Ā:
ω_{a,b}(g,h)(Ψ⊗f) = χ_S(det h_A) χ_T(det g_A)⁻¹ |det g_A|^{n′/2} |det h_A|^{−n/2} ·
Ψ(h⁻¹·g)⊗f, with n = rk S, n′ = rk T, and χ_S, χ_T given by `AutChar.spaceChar`. -/
lemma pairWeil_name_on (hg : g ∈ supportedOn n A) (hh : h ∈ supportedOn n' A) f : pairWeil S T a b
  (g, h) (name _ A Ψ f) = ((a.spaceChar (card n)).1 (detOn A h.1) / (b.spaceChar (card n')).1
  (detOn A g.1) * √(ideleAbs (detOn A g.1)) ^ card n' / √(ideleAbs (detOn A h.1)) ^ card n : ℂ) •
  name _ A (Ψ <| matToVec <| h⁻¹.1.1 * vecToMat · * g.1.1) f := by
  rw [pairWeil_apply, onHom_fin, ω_name_on, smul_smul, eq_div_of_mul_eq'
    (by aesop : detOn A _ * detOn A g.1 ^ card n' = detOn A h.1 ^ card n)] <;>
    simp [det_of_supportedOn hA, AutChar.spaceChar, AutChar.baseChange_apply_coe_toFun, *]
  congr 1; simp [chiAdelic, mul_pow, field, ← Complex.inv_eq_conj]
```
