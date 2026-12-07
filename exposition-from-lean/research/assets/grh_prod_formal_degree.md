---
type: lemma
title: "The product of compact formal degrees equals the Weyl representation dimension"
status: draft
source:
  kind: note
depends_on: [lib_schur_orthogonality, grh_scalar_of_commute_schur, lib_schur_module_irreducible, grh_weyl_norm_sq_weyl_eval_perm_array, grh_weyl_gram_is_symm, grh_gram_form_conj_weyl_rep_eq_ds_coeff, grh_ds_coeff_inv, grh_has_gap, grh_is_haar_measure_haar_u, grh_is_probability_measure_haar_u, grh_schur_map]
uses_definitions: [grh_weyl_index, grh_gram_form, grh_highest_vector, grh_is_hc_param_2, grh_haar_u, grh_ds_coeff, grh_schur_2, grh_conj_weyl_rep, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsHCParam.prod_formalDegree"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "71-75"
  statement_hash: "c0f3ec73993a"
  proof_hash: "0dd5b5d4ed08"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, put $`N=|n|`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, $`e\colon\Phi\to\mathbb Z`$, and $`l\colon\Phi\to(n\to\mathbb Z)`$. Assume that for every $`w\in\Phi`$, the map $`l_w`$ is injective and, for every $`i\in n`$, there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
l_w(i)=2\left(e(w)+\sum_{p< h< N}\kappa(w)(h)\right)+N-1-2p,
```

where the right-hand side is evaluated in $`\mathbb Z`$. That is, $`l`$ [is twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$.

Let $`U=\{g\in\mathrm{GL}_n(\mathbb C):g^*g=1\}`$ with the measure $`\mu=\mu_1`$, the [Cayley-chart measure](../definitions/grh_haar_u.md) $`d\mu_J`$ at $`J=1`$. Write $`\psi_w`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) of $`l_w`$ with all signs $`+1`$, evaluated on the underlying matrix of $`g\in U`$. Its formal degree is

```math
\mathrm{deg}(l_w)=\left(\int_U |\psi_w(g)|^2\,d\mu(g)\right)^{-1}.
```

The integral is the Bochner integral, which is zero for a nonintegrable function, and $`0^{-1}=0`$. Let $`I_{n,\kappa}`$ be the [Weyl index set](../definitions/grh_weyl_index.md), the finite set of families that choose at each $`w`$ a filling from the chosen standard tableau set with rows indexed by $`n`$, heights $`h< N`$, and $`\kappa(w)(h)`$ columns of height $`h`$. Then

```math
\prod_{w\in\Phi}\mathrm{deg}(l_w)=|I_{n,\kappa}|\quad\text{in }\mathbb R.
```

Here $`|I_{n,\kappa}|`$ is the complex dimension of the representation on $`\mathbb C^{I_{n,\kappa}}`$. The empty product is $`1`$.

## Proof

**Claim (Schur orthogonality in the Weyl model).** Let $`\Phi,n,\kappa`$ be as above, $`e\colon\Phi\to\mathbb Z`$, $`V=\mathbb C^{I_{n,\kappa}}`$, and let $`K=\prod_{w\in\Phi}\mathrm U(1_n)`$ carry the product measure $`dx`$ of the [Cayley-chart measures](../definitions/grh_haar_u.md) $`\mu_1`$. Since $`n`$ is finite and $`1_n`$ is a Hermitian involution ($`1_n^*=1_n`$ and $`1_n^2=1_n`$), each factor $`\mathrm U(1_n)`$ (with the subspace topology from $`M_n(\mathbb C)`$) is closed and bounded in $`M_n(\mathbb C)`$, hence compact and second-countable Hausdorff, and $`\mu_1`$ is a left Haar measure by [the Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md) with total mass $`\mu_1(\mathrm U(1_n))=1`$ by [the Cayley-chart measure on the compact unitary group has total mass one](grh_is_probability_measure_haar_u.md). Because $`\Phi`$ is finite, $`K`$ is compact Hausdorff and its Borel $`\sigma`$-algebra coincides with the product of the factor Borel $`\sigma`$-algebras; since left translation on $`K`$ acts factorwise, $`dx`$ is a left-invariant Borel probability measure on $`K`$ (invariance on measurable rectangles extends to all Borel sets because $`dx`$ is finite, and the total mass is $`\prod_{w\in\Phi}\mu_1(\mathrm U(1_n))=1`$, including the empty product when $`\Phi=\emptyset`$). Write $`\rho=\overline\rho_{\kappa,e}`$ for the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) and $`\gamma(\xi,\eta)=\langle\xi,\eta\rangle_{G_{n,\kappa}}`$ for the [Gram form](../definitions/grh_gram_form.md). Then for every linear functional $`f`$ on $`V`$ and all $`a,b,c\in V`$,
```math
\int_Kf(\rho(x)c)\,\gamma\bigl(a,\rho(x^{-1})b\bigr)\,dx=|I_{n,\kappa}|^{-1}\,\gamma(a,c)\,f(b).
```

*Proof.* We first show that $`x\mapsto\rho(x)`$ is continuous on $`K`$. Let $`R=\mathbb C[X_{w,r,s}\mid w\in\Phi,\ r,s\in n]`$ be the complex polynomial ring in the entries of a universal tuple $`X=(X_w)_{w\in\Phi}`$ of $`n\times n`$ matrices, where $`(X_w)_{r,s}=X_{w,r,s}`$, and form the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa^R(X)`$ over $`R`$ with source and target row families both equal to the constant family $`w\mapsto n`$. Its entries $`P_{ij}=S_\kappa^R(X)_{ij}\in R`$ ($`i,j\in I_{n,\kappa}`$) are fixed polynomials in the finitely many variables $`X_{w,r,s}`$. For any complex matrix tuple $`A=(A_w)_{w\in\Phi}\in\prod_{w\in\Phi}M_n(\mathbb C)`$, let $`\mathrm{ev}_A\colon R\to\mathbb C`$ be the unique unital $`\mathbb C`$-algebra homomorphism sending $`X_{w,r,s}`$ to $`(A_w)_{r,s}`$, so that $`X^{\mathrm{ev}_A}=A`$. Because $`R`$ and $`\mathbb C`$ are commutative rings, $`\Phi`$ and $`n`$ are finite, and the source and target row sets both equal $`n`$ at every $`w\in\Phi`$ (so $`|n|\le|n|`$ and the intermediate-height condition $`|n|< h<|n|`$ is vacuous), [Schur matrices commute with extension of coefficients](grh_schur_map.md) applies to $`\mathrm{ev}_A`$ and gives
```math
S_\kappa^{\mathbb C}(A)=S_\kappa^{\mathbb C}(X^{\mathrm{ev}_A})=\mathrm{ev}_A\bigl(S_\kappa^R(X)\bigr).
```
Thus $`S_\kappa(A)_{ij}=P_{ij}(A)`$ for every $`i,j\in I_{n,\kappa}`$, proving that the entries of $`S_\kappa(A)`$ are polynomials in the entries of $`A`$ and hence that $`A\mapsto S_\kappa(A)`$ is continuous on $`\prod_{w\in\Phi}M_n(\mathbb C)`$. By the definitions of $`\overline\rho_{\kappa,e}`$ and the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), the matrix of $`\rho(x)`$ for $`x=(x_w)_{w\in\Phi}\in K`$ is $`\bigl(\prod_{w\in\Phi}\det(\overline{x_w})^{e(w)}\bigr)S_\kappa(\overline x)`$, where $`\overline x=(\overline{x_w})_{w\in\Phi}`$ is the entrywise complex conjugate. Entrywise conjugation is continuous on $`K\subseteq\prod_{w\in\Phi}M_n(\mathbb C)`$, the determinant is polynomial on $`M_n(\mathbb C)`$ and nowhere vanishing on $`\mathrm U(1_n)`$ (since $`\overline{x_w}^*\overline{x_w}=1_n`$ implies $`|\det(\overline{x_w})|=1`$), and each integer power $`z\mapsto z^{e(w)}`$ is continuous on $`\mathbb C^\times`$. Hence $`x\mapsto\rho(x)`$ is continuous on $`K`$. Moreover, inversion on $`\mathrm U(1_n)`$ is conjugate transposition $`x_w^{-1}=x_w^*`$, so $`x\mapsto x^{-1}`$ is also continuous on $`K`$.

Let $`M\in\mathrm{End}_{\mathbb C}(V)`$ be the linear operator $`v\mapsto\gamma(a,v)c`$ (linear because $`\gamma`$ is $`\mathbb C`$-linear in its second argument). Since $`x\mapsto\rho(x)M\rho(x^{-1})`$ is continuous on the compact group $`K`$ and $`dx`$ is a finite Borel measure, this map is Bochner integrable, and every linear map on the finite-dimensional space $`\mathrm{End}_{\mathbb C}(V)`$ is continuous and commutes with the integral $`B=\int_K\rho(x)M\rho(x^{-1})\,dx`$. Since $`\rho`$ is a group homomorphism, left invariance of $`dx`$ gives
```math
\rho(y)B\rho(y)^{-1}=\int_K\rho(yx)M\rho((yx)^{-1})\,dx=B
```
for every $`y\in K`$. For any tuple $`g=(g_w)_{w\in\Phi}`$ of unitary matrices ($`g_w^*g_w=1_n`$), the entrywise conjugate tuple $`y=\overline g`$ satisfies $`\overline{g_w}^*\overline{g_w}=\overline{g_w^*g_w}=1_n`$, so $`y\in K`$, and the matrix of $`\rho(y)`$ is $`\bigl(\prod_{w\in\Phi}\det(g_w)^{e(w)}\bigr)S_\kappa(g)`$ with a nonzero scalar factor; hence $`B`$ commutes with $`S_\kappa(g)`$. By [Schur's lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md), which is the irreducibility of the Schur modules of [Schur modules are irreducible](../library/fulton_harris_representation_theory/assets/lib_schur_module_irreducible.md) written in the tableau basis, $`B=z\cdot1`$ for some $`z\in\mathbb C`$. In the standard basis $`(e_i)_{i\in I_{n,\kappa}}`$ of $`V`$, the matrix of $`M`$ has $`(i,j)`$-entry $`c_i\,\gamma(a,e_j)`$, so $`\mathrm{tr}M=\sum_{i\in I_{n,\kappa}}c_i\,\gamma(a,e_i)=\gamma(a,c)`$. Taking traces, $`\mathrm{tr}(\rho(x)M\rho(x^{-1}))=\mathrm{tr}M=\gamma(a,c)`$ for every $`x\in K`$, and $`dx`$ has mass $`1`$, so $`z\,|I_{n,\kappa}|=\gamma(a,c)`$; here $`I_{n,\kappa}`$ is nonempty, since otherwise the evaluation vector at any family of bijections $`n\to\{0,\dots,|n|-1\}`$ would have squared Gram norm $`0`$, contradicting [Weyl evaluation at a permutation array](grh_weyl_norm_sq_weyl_eval_perm_array.md). Thus $`z=|I_{n,\kappa}|^{-1}\gamma(a,c)`$. Finally, applying $`T\mapsto f(Tb)`$ to the definition of $`B`$ gives
```math
z\,f(b)=f(Bb)=\int_Kf\bigl(\rho(x)M\rho(x^{-1})b\bigr)\,dx=\int_Kf(\rho(x)c)\,\gamma\bigl(a,\rho(x^{-1})b\bigr)\,dx.
```

The Claim is the [Schur orthogonality relation for a compact group](../library/bump_lie_groups/assets/lib_schur_orthogonality.md), written in the Weyl model, where the Gram form need not be invariant and the trace computation replaces the invariant inner product.

**The highest vector has Gram norm $`1`$.** The array defining $`v^+_{\kappa,l}`$ is the indicator array of the family of bijections $`n\to\{0,\dots,|n|-1\}`$, $`a\mapsto\#\{b\in n:l_w(b)>l_w(a)\}`$; these are bijections because each $`l_w`$ is injective. By [Weyl evaluation at a permutation array](grh_weyl_norm_sq_weyl_eval_perm_array.md), $`\mathrm{Re}\gamma(v^+,v^+)=1`$, and $`\gamma(v^+,v^+)`$ is real because the integer matrix $`G_{n,\kappa}`$ is symmetric ([symmetry of the Weyl Gram matrix](grh_weyl_gram_is_symm.md)). Hence $`\gamma(v^+,v^+)=1`$.
Here $`v^+=v^+_{\kappa,l}`$ is the [highest vector](../definitions/grh_highest_vector.md).

**The coefficient.** By the [highest-vector coefficient formula](grh_gram_form_conj_weyl_rep_eq_ds_coeff.md), which applies because $`l`$ is twice the Harish–Chandra parameter of $`(\kappa,e)`$,
```math
\gamma\bigl(v^+,\rho(x)v^+\bigr)=\prod_{w\in\Phi}\overline{\psi_w(x_w)}\qquad(x\in K).
```
For each $`w`$, $`l_w`$ has gap $`0`$ by [every real gap bound holds for all-positive Harish–Chandra parameters](grh_has_gap.md) (explicitly, $`l_w`$ is injective, $`l_w(i)+N-1=2\bigl(e(w)+\sum_{p< h< N}\kappa(w)(h)+N-1-p\bigr)`$ is even, and all signs are equal), so [inversion conjugates the Flensted–Jensen coefficient](grh_ds_coeff_inv.md): $`\psi_w(g^{-1})=\overline{\psi_w(g)}`$ for every $`g\in U`$. Hence $`\gamma\bigl(v^+,\rho(x^{-1})v^+\bigr)=\prod_{w\in\Phi}\overline{\psi_w(x_w^{-1})}=\prod_{w\in\Phi}\psi_w(x_w)`$.

**Conclusion.** Apply the Claim with $`f=\gamma(v^+,\cdot)`$ and $`a=b=c=v^+`$. Using $`\gamma(v^+,v^+)=1`$, the two coefficient formulas, and $`\overline{\psi_w(x_w)}\,\psi_w(x_w)=|\psi_w(x_w)|^2`$, we obtain
```math
\int_K\prod_{w\in\Phi}|\psi_w(x_w)|^2\,dx=|I_{n,\kappa}|^{-1}\qquad\text{in }\mathbb C.
```
To justify Fubini's theorem, we show that each $`\psi_w`$ is continuous on $`U`$. Evaluating the highest-vector coefficient identity at the identity tuple $`1=(1_n)_{u\in\Phi}\in K`$ gives
```math
\prod_{u\in\Phi}\overline{\psi_u(1_n)}=\gamma\bigl(v^+,\rho(1)v^+\bigr)=\gamma(v^+,v^+)=1.
```
Hence for each $`w\in\Phi`$, the constant $`c_w=\prod_{u\in\Phi\setminus\{w\}}\overline{\psi_u(1_n)}`$ is nonzero (as $`c_w\,\overline{\psi_w(1_n)}=1`$). Let $`\iota_w\colon U\to K`$ be the continuous map placing $`g\in U`$ in coordinate $`w`$ and $`1_n`$ in all coordinates $`u\ne w`$. Evaluating the highest-vector coefficient identity at $`\iota_w(g)`$ yields
```math
\overline{\psi_w(g)}=c_w^{-1}\,\gamma\bigl(v^+,\rho(\iota_w(g))v^+\bigr)\qquad(g\in U).
```
Since $`x\mapsto\rho(x)`$ is continuous on $`K`$, $`\iota_w`$ is continuous, and $`\gamma(v^+,\cdot)`$ is a continuous linear functional on the finite-dimensional space $`V`$, it follows that $`\overline{\psi_w}`$, and hence $`\psi_w`$ and $`|\psi_w|^2`$, are continuous on the compact group $`U`$. Consequently each $`|\psi_w|^2`$ is bounded and integrable on the probability space $`(U,\mu)`$, and the product $`x\mapsto\prod_{w\in\Phi}|\psi_w(x_w)|^2`$ is integrable on $`(K,dx)`$. Because the inclusion $`\mathbb R\hookrightarrow\mathbb C`$ is continuous and $`\mathbb R`$-linear, it commutes with the Bochner integral, so the real-valued integral $`\int_K\prod_{w\in\Phi}|\psi_w(x_w)|^2\,dx`$ equals $`|I_{n,\kappa}|^{-1}`$ in $`\mathbb R`$. By Fubini's theorem for the finite product of probability spaces $`(K,dx)=\bigl(\prod_{w\in\Phi}U,\bigotimes_{w\in\Phi}\mu\bigr)`$,
```math
\prod_{w\in\Phi}\int_U|\psi_w(g)|^2\,d\mu(g)=\int_K\prod_{w\in\Phi}|\psi_w(x_w)|^2\,dx=|I_{n,\kappa}|^{-1}\qquad\text{in }\mathbb R.
```
Since $`|I_{n,\kappa}|\ge1`$, this product is nonzero, so every factor is a nonzero real number and equals $`\mathrm{deg}(l_w)^{-1}`$. Taking reciprocals gives $`\prod_{w\in\Phi}\mathrm{deg}(l_w)=|I_{n,\kappa}|`$ in $`\mathbb R`$. For $`\Phi`$ empty both sides are $`1`$, since the empty product is $`1`$ and the empty Cartesian product $`I_{n,\kappa}`$ has cardinality $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L71-L75)

```lean
/-- If l is twice the Harish-Chandra parameter of (κ, e), the product over w of the formal
degrees `formalDegree` of l_w
for the compact group U(n) equals the dimension of the representation of weight κ. -/
lemma IsHCParam.prod_formalDegree : ∏ w, (l w).formalDegree = card (WeylIndex n κ) := inv_injective
  (ofReal_injective (by simpa [h.gramForm_conjWeylRep_eq_dsCoeff, h _, ↓dsCoeff_inv (h.hasGap _ 0),
  formalDegree, Pi.inv_def, ← prod_mul_distrib, conj_mul',
  ← integral_fintype_prod_eq_prod, ← integral_complex_ofReal, gramForm_highestVector_self] using!
  (fun v ↦ schur_orthogonality e (gramForm v) v v v) (highestVector κ l)))
```
