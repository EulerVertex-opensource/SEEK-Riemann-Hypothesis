---
type: lemma
title: "Integrated zero terms determine the Fock vector"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_integrated, grh_gap_mixed_term_omega_vac_elem, grh_vac_elem_mem_finite_part, grh_proj_real_of_mem_finite_part, grh_data_inner_vac_elem_vac_elem]
uses_definitions: [grh_integrated, grh_proj_real, grh_vac_elem, grh_vacuum_fn, grh_weil_data, grh_space_2, grh_splitting, grh_splitting_zero_term, grh_data_inner, grh_real_inner, grh_model_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eq_of_integrated_zeroTerm_eq"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "32-37"
  statement_hash: "7a4124b947de"
  proof_hash: "5bffd4a6099b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring. Let $`n,n_0,p`$ be finite index sets and let $`s:n\to\{\pm1\}`$ and $`s_0:n_0\to\{\pm1\}`$. Let $`V`$ and $`V_0`$ be [Hermitian spaces with chosen adelic frames](../definitions/grh_space_2.md) of signs $`s`$ and $`s_0`$, respectively. In each frame the Gram matrix is the diagonal sign matrix at every infinite place and the identity at the finite places. Fix a [splitting](../definitions/grh_splitting.md) $`D\in\mathrm{Spl}_p(V,V_0)`$ of $`V`$ over $`V_0`$ with index set $`p`$ and an element $`t\in\mathrm{GL}_p(\mathbb A_E)`$. Assume that the identity in the adelic unitary group for $`s`$ is adapted to $`t`$ for $`D`$. This means that the column-block matrix $`[\,l_{\mathbb A}(t^{-1})^*\mid k_{\mathbb A}t\mid i_{\mathbb A}\,]`$, formed using the splitting maps in the chosen adelic frames, has orthonormal columns at every infinite place and integral entries at every finite place.

Write $`P^\infty_V`$ for the [real vacuum projection](../definitions/grh_proj_real.md), $`Z_D:\mathcal S(V)\to\mathcal S(V_0)`$ for the [zero-term operator](../definitions/grh_splitting_zero_term.md) along $`k`$, and $`I_{V_0}`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) of $`V_0`$. Let $`v,u`$ lie in the Fock reproducing space on $`\mathbb C^{V_E^\infty\times n_0}`$ with sign $`s_0(a)`$ at coordinate $`(\tau,a)`$, Gaussian vacuum $`e^{-\|y\|^2/2}`$, and Lebesgue measure divided by $`\pi^{|V_E^\infty\times n_0|}`$. If for every $`f`$ in the adelic reproducing space $`\mathcal S(V)`$ one has

```math
I_{V_0}(v)\bigl(Z_D(P^\infty_V f)\bigr)=I_{V_0}(u)\bigl(Z_D(P^\infty_V f)\bigr),
```

then $`v=u`$.

## Proof

Let $`\varphi^\circ_V`$ and $`\varphi^\circ_{V_0}`$ be the two adelic [vacuum vectors](../definitions/grh_vac_elem.md). [The vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md) of the corresponding space. Since [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md), applying this in the two spaces gives $`P^\infty_V\varphi^\circ_V=\varphi^\circ_V`$ and $`P^\infty_{V_0}\varphi^\circ_{V_0}=\varphi^\circ_{V_0}`$.

Apply the [formula for the mixed term of the Weil translates of the vacuum along an adapted splitting](grh_gap_mixed_term_omega_vac_elem.md) with the group element equal to the identity, and evaluate the resulting mixed term at the zero vector in $`\mathbb A_E^p`$. The Weil representation sends the identity to the identity operator, and the mixed term at zero is $`Z_D`$. Also $`t^*0=0`$. The adelic vacuum function of index set $`p`$ has value $`1`$ at zero. Its Gaussian factor is $`1`$, the zero finite vector belongs to the defining lattice, and the finite additive character takes the value $`1`$ at zero. Thus the scalar in the mixed-term formula is $`c|\varphi^\circ_{\mathbb A}(0)|^2=c`$, where the adapted-vacuum formula gives $`c\in\mathbb C`$ with $`c\ne0`$. Consequently $`Z_D(P^\infty_V\varphi^\circ_V)=c\varphi^\circ_{V_0}`$.

Put $`w=v-u`$. The assumed equality at $`f=\varphi^\circ_V`$ and linearity of $`I_{V_0}`$ in the Fock vector give $`I_{V_0}(w)(c\varphi^\circ_{V_0})=0`$. Linearity in the adelic vector gives $`cI_{V_0}(w)\varphi^\circ_{V_0}=0`$, so $`I_{V_0}(w)\varphi^\circ_{V_0}=0`$.

Write $`\langle\cdot,\cdot\rangle_{V_0}`$ for the [inner product](../definitions/grh_data_inner.md) on $`\mathcal S(V_0)`$ and $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ for the [Fock inner product](../definitions/grh_real_inner.md). Applying the [factorization of the adelic inner product for integrated Fock vectors](grh_data_inner_integrated.md) to the pair $`(w,\varphi^\circ_{V_0})`$ in both slots gives

```math
\begin{aligned}
0
&=\bigl\langle I_{V_0}(w)\varphi^\circ_{V_0},I_{V_0}(w)\varphi^\circ_{V_0}\bigr\rangle_{V_0}\\
&=\langle w,w\rangle_{\mathcal F}\,\bigl\langle P^\infty_{V_0}\varphi^\circ_{V_0},P^\infty_{V_0}\varphi^\circ_{V_0}\bigr\rangle_{V_0}\\
&=\langle w,w\rangle_{\mathcal F}.
\end{aligned}
```

The last equality uses $`P^\infty_{V_0}\varphi^\circ_{V_0}=\varphi^\circ_{V_0}`$ and the [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md) $`\langle \varphi^\circ_{V_0},\varphi^\circ_{V_0}\rangle_{V_0}=1`$. The Fock pairing is the [model form](../definitions/grh_model_inner.md) of the Fock model, so definiteness of the vacuum model pairing gives $`w=0`$. Hence $`v=u`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/FourierCoefficient.lean#L32-L37)

```lean
lemma eq_of_integrated_zeroTerm_eq {v u} (e : ∀ f, V₀.integrated v (D.zeroTerm (V.projReal f)) =
  V₀.integrated u (D.zeroTerm (V.projReal f))) :
  v = u := sub_eq_zero.1 (eq_zero_of_modelInner_self (by
  obtain ⟨⟨⟩, _⟩ := h.mixedTerm_omega_vacElem,
    V₀.dataInner_integrated (v - u) (v - u) V₀.vacElem V₀.vacElem, e V.vacElem
  simp_all [-sub_eq_zero, ← mixedTerm_zero, vacuumFn]))
```
