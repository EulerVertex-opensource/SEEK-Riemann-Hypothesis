---
type: lemma
title: "A split integral mixed Cartan embedding of Weyl lattices"
status: draft
source:
  kind: note
depends_on: [grh_exists_dual_isometry, grh_ext_weyl_eval, grh_sum_coords_nabla_basis, grh_eval_to_poly, grh_to_poly_weyl_eval, grh_schur_mul_vec_weyl_eval_of_det_exp_zero]
uses_definitions: [grh_mixed_weight, grh_mixed_cartan_embedding, grh_weyl_index, grh_weyl_index_fam, grh_nabla_basis, grh_weyl_eval, grh_weyl_gram, grh_nabla_fam, grh_nabla_combination, grh_tableau_poly, grh_diagram_weight, grh_to_poly, grh_weyl_kernel, grh_schur_2, grh_schur_det_exp, grh_perm_array, grh_weyl_rep, grh_row_pos]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "nonempty_mixedCartanEmbedding"
  module: "Lib.GLn.Dual.MixedCartan"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/MixedCartan.lean"
  lines: "34-43"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, put $`r=|n|`$, and let $`k_+,k_-\colon\Phi\to(\mathbb N\to\mathbb N)`$ be arbitrary. Let $`\mathrm{mix}(k_+,k_-)`$ be their [mixed column multiplicity](../definitions/grh_mixed_weight.md),

```math
\mathrm{mix}(k_+,k_-)(\tau,i)=k_+(\tau,i)+k_-\bigl(\tau,\max(r-i,0)\bigr).
```

Then there exists a [mixed Cartan embedding](../definitions/grh_mixed_cartan_embedding.md) for $`(k_+,k_-,\mathrm{mix}(k_+,k_-))`$: an integer matrix $`M`$ with rows indexed by $`I_{k_+}\times I_{k_-}`$ and columns indexed by $`I_{\mathrm{mix}(k_+,k_-)}`$ that has an integer left inverse, satisfies the Gram identity $`M^{\mathsf T}(G_{k_+}\otimes G_{k_-})M=G_{\mathrm{mix}(k_+,k_-)}`$, and satisfies the evaluation and intertwining identities of that definition over every field of characteristic zero.

## Proof

Throughout, $`r=|n|`$, all row families are the constant family $`\tau\mapsto n`$, and for a multiplicity function $`\lambda`$ we write $`I_\lambda=I_{n,\lambda}`$ for the [Weyl index set](../definitions/grh_weyl_index.md), $`b_{\lambda,i}=b_i^{A,n,\lambda}`$ for the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) over a coefficient ring $`A`$ (fixed by context), $`b_\lambda(y)=(b_{\lambda,i}(y))_{i\in I_\lambda}`$ for the [Weyl evaluation vector](../definitions/grh_weyl_eval.md), and $`G_\lambda`$ for the [Weyl Gram matrix](../definitions/grh_weyl_gram.md), also for its entrywise image in any ring. Kronecker products use ordered pairs of indices: $`(A\otimes B)_{(p,q),(p',q')}=A_{pp'}B_{qq'}`$ and $`(u\otimes v)_{(p,q)}=u_pv_q`$. We use the mixed-product rule $`(A\otimes B)(C\otimes D)=AC\otimes BD`$, the rule $`(A\otimes B)(u\otimes v)=Au\otimes Bv`$, and $`(A\otimes B)^{\mathsf T}=A^{\mathsf T}\otimes B^{\mathsf T}`$.

Define $`\kappa'\colon\Phi\to(\mathbb N\to\mathbb N)`$ by $`\kappa'_\tau(i)=k_{-,\tau}(\max(r-i,0))`$ and put $`\mu=k_++\kappa'`$ (pointwise sum). By the definition of the [mixed column multiplicity](../definitions/grh_mixed_weight.md), $`\mu=\mathrm{mix}(k_+,k_-)`$ as functions $`\Phi\times\mathbb N\to\mathbb N`$, so it suffices to construct a mixed Cartan embedding for $`(k_+,k_-,\mu)`$.

**Step 0 (two general facts).**

*(a) Linear independence.* Let $`A`$ be an integral domain containing an infinite subset (for instance $`\mathbb Z`$ or a field of characteristic zero), $`\lambda`$ a multiplicity function, and $`d\in A^{I_\lambda}`$ with $`\sum_k d_kb_{\lambda,k}=0`$. The $`A`$-linear maps $`\ell(v)=\sum_kd_kv_k`$ and $`\ell'=0`$ from $`A^{I_\lambda}`$ to the free module $`A`$ satisfy $`\ell(b_\lambda(y))=0=\ell'(b_\lambda(y))`$ for every array $`y`$. By the result that [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md), applied with $`e=0`$ (so $`\Delta^0_n=1\ne0`$) and $`s=A`$, we get $`\ell=0`$, that is $`d=0`$. So $`(b_{\lambda,k})_k`$ is linearly independent over $`A`$. The same result applied with an arbitrary free target module will be used below in the form: two $`A`$-linear maps on $`A^{I_\lambda}`$ that agree on every $`b_\lambda(y)`$ are equal.

*(b) Semi-invariance of tableau minor products.* Let $`A`$ be a commutative ring, $`\lambda`$ a multiplicity function, and for each $`\tau`$ let $`T_\tau`$ be any filling with rows in $`n`$ and $`\lambda_\tau(h)`$ columns of height $`h`$ for each $`h< r`$ (not necessarily a chosen one). Then $`f=\prod_\tau\Delta^{\iota_\tau}_{T_\tau}`$, with $`\iota_\tau(a)=(\tau,a)`$, lies in the module $`\nabla_{A,n,\lambda}`$ of [Borel semi-invariants](../definitions/grh_nabla_fam.md). Indeed, consider one factor $`\det(y_{(\tau,t_a),c})_{0\le a,c< h}`$ of $`f`$ with rows $`t_a\in n`$. Under the substitution $`y_{(\tau,t),c}\mapsto\sum_{i\le c}y_{(\tau,t),i}\beta_{\tau,i,c}`$, the $`h\times h`$ matrix $`Y=(y_{(\tau,t_a),i})_{a,i< h}`$ becomes $`YB`$, where $`B=(\beta_{\tau,i,c})_{i,c< h}`$ with $`\beta_{\tau,i,c}`$ replaced by $`0`$ for $`i>c`$; only indices $`i\le c< h`$ occur. Since $`B`$ is upper triangular, the minor is multiplied by $`\det B=\prod_{i< h}\beta_{\tau,i,i}`$. Multiplying over all factors, $`f`$ is multiplied by $`\prod_{\tau,i}\beta_{\tau,i,i}^{\ell(\tau,i)}`$ with $`\ell(\tau,i)=\sum_{h< r}\lambda_\tau(h)\,[i< h]=\sum_{i< h< r}\lambda_\tau(h)`$. This is the diagram weight of $`\lambda`$, which is the weight in the definition of $`\nabla_{A,n,\lambda}`$; factors with exponent $`0`$ equal $`1`$, so the product over the support agrees. Hence $`f\in\nabla_{A,n,\lambda}`$, and by the [coordinate formula for semi-invariants](grh_sum_coords_nabla_basis.md) $`f`$ is an $`A`$-linear combination of the $`b_{\lambda,k}`$, $`k\in I_\lambda`$, with coefficients given by the chosen section.

**Step 1 (the comultiplication matrix).** For $`p\in I_{k_+}`$ and $`q\in I_{\kappa'}`$ the product $`b_{k_+,p}b_{\kappa',q}`$ over $`\mathbb Z`$ is, block by block, the tableau polynomial of the filling obtained by placing at each height $`h`$ the $`k_{+,\tau}(h)`$ columns of $`p_\tau`$ followed by the $`\kappa'_\tau(h)`$ columns of $`q_\tau`$. This filling has $`\mu_\tau(h)`$ columns of height $`h`$, so by Step 0(b) the product lies in the range of the linear combination map $`c\mapsto\sum_kc_kb_{\mu,k}`$ over $`\mathbb Z`$, and the chosen section $`s_\mu`$ of that map returns a preimage. Define the integer matrix $`C`$ with rows indexed by $`I_{k_+}\times I_{\kappa'}`$ and columns by $`I_\mu`$ by $`C_{(p,q),k}=s_\mu(b_{k_+,p}b_{\kappa',q})(k)`$. Then over $`\mathbb Z`$

```math
\sum_{k\in I_\mu}C_{(p,q),k}\,b_{\mu,k}=b_{k_+,p}\,b_{\kappa',q}.
```

For a ring $`A`$ let $`C_A`$ be the entrywise image of $`C`$. Applying the coefficient map $`\mathbb Z\to A`$ (which sends each $`b_{\lambda,k}`$ over $`\mathbb Z`$ to $`b_{\lambda,k}`$ over $`A`$) and evaluating at an array $`y`$ over $`A`$ gives, for every commutative ring $`A`$ and every $`y`$,

```math
C_A\,b_\mu(y)=b_{k_+}(y)\otimes b_{\kappa'}(y). \qquad\text{(1)}
```

**Step 2 (integral left inverse of $`C`$).** Fix $`k\in I_\mu`$. Split each filling $`k_\tau`$ into the filling $`k^{(1)}_\tau`$ formed by the first $`k_{+,\tau}(h)`$ columns at each height $`h`$ and the filling $`k^{(2)}_\tau`$ formed by the remaining $`\kappa'_\tau(h)`$ columns. Then $`b_{\mu,k}=f_1f_2`$ with $`f_1=\prod_\tau\Delta^{\iota_\tau}_{k^{(1)}_\tau}`$ and $`f_2=\prod_\tau\Delta^{\iota_\tau}_{k^{(2)}_\tau}`$. By Step 0(b) over $`\mathbb Z`$ there are $`a^{(k)}\in\mathbb Z^{I_{k_+}}`$ and $`c^{(k)}\in\mathbb Z^{I_{\kappa'}}`$ with $`f_1=\sum_pa^{(k)}_pb_{k_+,p}`$ and $`f_2=\sum_qc^{(k)}_qb_{\kappa',q}`$. By Step 1,

```math
b_{\mu,k}=\sum_{p,q}a^{(k)}_pc^{(k)}_q\,b_{k_+,p}b_{\kappa',q}=\sum_{k'\in I_\mu}\Bigl(\sum_{p,q}a^{(k)}_pc^{(k)}_qC_{(p,q),k'}\Bigr)b_{\mu,k'}.
```

By Step 0(a) over $`\mathbb Z`$, $`\sum_{p,q}a^{(k)}_pc^{(k)}_qC_{(p,q),k'}=[k=k']`$. So the integer matrix $`L`$ with $`L_{k,(p,q)}=a^{(k)}_pc^{(k)}_q`$ satisfies $`LC=\mathrm{Id}_{I_\mu}`$.

**Step 3 (Gram identity for $`C`$).** We show $`C^{\mathsf T}(G_{k_+}\otimes G_{\kappa'})C=G_\mu`$ over $`\mathbb Z`$. For a multiplicity function $`\lambda`$ and arrays $`x,y`$ over $`\mathbb Z`$, [evaluation of the Gram polynomial](grh_eval_to_poly.md) at $`x`$ and the fact that [the Gram polynomial of a Weyl evaluation vector is the Weyl kernel](grh_to_poly_weyl_eval.md) give

```math
b_\lambda(x)^{\mathsf T}G_\lambda\,b_\lambda(y)=\mathrm{ev}_x\bigl(\mathrm{poly}_\lambda(b_\lambda(y))\bigr)=\mathrm{ev}_x f^+_\lambda(y^{\mathsf T}X). \qquad\text{(2)}
```

By the product formula for the [Weyl kernel](../definitions/grh_weyl_kernel.md), $`f^+_\lambda(y^{\mathsf T}X)=\prod_\tau\prod_{h< r}D_{\tau,h}^{\lambda_\tau(h)}`$, where $`D_{\tau,h}`$ is the determinant of $`((Y_\tau^{\mathsf T}X_\tau)_{i,j})_{i,j< h}`$ and does not depend on $`\lambda`$. Hence $`f^+_{k_+}(y^{\mathsf T}X)\,f^+_{\kappa'}(y^{\mathsf T}X)=f^+_\mu(y^{\mathsf T}X)`$. Using (1) at $`x`$ and at $`y`$, the Kronecker rules and (2) three times,

```math
\begin{aligned}
b_\mu(x)^{\mathsf T}C^{\mathsf T}(G_{k_+}\otimes G_{\kappa'})C\,b_\mu(y)
&=\bigl(b_{k_+}(x)\otimes b_{\kappa'}(x)\bigr)^{\mathsf T}\bigl(G_{k_+}b_{k_+}(y)\otimes G_{\kappa'}b_{\kappa'}(y)\bigr)\\
&=\bigl(b_{k_+}(x)^{\mathsf T}G_{k_+}b_{k_+}(y)\bigr)\bigl(b_{\kappa'}(x)^{\mathsf T}G_{\kappa'}b_{\kappa'}(y)\bigr)\\
&=\mathrm{ev}_xf^+_\mu(y^{\mathsf T}X)=b_\mu(x)^{\mathsf T}G_\mu\,b_\mu(y).
\end{aligned}
```

Write $`Q=C^{\mathsf T}(G_{k_+}\otimes G_{\kappa'})C`$. For fixed $`y`$, the linear forms $`v\mapsto v^{\mathsf T}Qb_\mu(y)`$ and $`v\mapsto v^{\mathsf T}G_\mu b_\mu(y)`$ on $`\mathbb Z^{I_\mu}`$ agree at every $`b_\mu(x)`$, so by Step 0(a) (the extension principle over $`\mathbb Z`$ with target $`\mathbb Z`$) they are equal, that is $`Qb_\mu(y)=G_\mu b_\mu(y)`$ for all $`y`$. Applying the same principle to the linear maps $`v\mapsto Qv`$ and $`v\mapsto G_\mu v`$ into the free module $`\mathbb Z^{I_\mu}`$ gives $`Q=G_\mu`$.

**Step 4 (equivariance of $`C`$).** Let $`R`$ be a field of characteristic zero and $`g=(g_\tau)_\tau`$ a family of $`n\times n`$ matrices over $`R`$. For an array $`y`$ put $`(gy)((\tau,b),q)=\sum_{a\in n}g_\tau(b,a)\,y((\tau,a),q)`$. For each $`\lambda\in\{k_+,\kappa',\mu\}`$, the [Schur matrix on Weyl evaluations](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md), applied with $`n'=n`$ and $`z=g`$, gives $`S_\lambda(g)b_\lambda(y)=b_\lambda(gy)`$. Its hypotheses hold because the source and target row sets coincide: $`r\le r`$, the condition on heights strictly between $`r`$ and $`r`$ is vacuous, and the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) is $`0`$. With (1) at $`y`$ and at $`gy`$,

```math
\bigl(S_{k_+}(g)\otimes S_{\kappa'}(g)\bigr)C_R\,b_\mu(y)=b_{k_+}(gy)\otimes b_{\kappa'}(gy)=C_R\,b_\mu(gy)=C_RS_\mu(g)\,b_\mu(y).
```

By Step 0(a) over $`R`$ (with free target $`R^{I_{k_+}\times I_{\kappa'}}`$),

```math
\bigl(S_{k_+}(g)\otimes S_{\kappa'}(g)\bigr)C_R=C_RS_\mu(g). \qquad\text{(3)}
```

**Step 5 (the duality matrix).** Fix the enumeration $`e=\iota\colon n\to\{0,\ldots,r-1\}`$ of the statement and let $`e'(a)=r-1-\iota(a)`$ be $`e`$ followed by reversal. For $`1\le h< r`$ we have $`\kappa'_\tau(h)=k_{-,\tau}(r-h)`$ by definition. Apply the [integral Gram isometry for complementary Weyl data](grh_exists_dual_isometry.md) to the constant row family $`n`$, with $`\kappa=k_-`$, the given $`\kappa'`$, and the enumerations $`e,e'`$. It yields integer matrices $`J\in\mathbb Z^{I_{k_-}\times I_{\kappa'}}`$ and $`J'\in\mathbb Z^{I_{\kappa'}\times I_{k_-}}`$ with $`J'J=1`$ and $`J^{\mathsf T}G_{k_-}J=G_{\kappa'}`$. Moreover, for every field $`R`$ of characteristic zero, with $`j=J_R`$, we have $`j\,b_{\kappa'}(\delta_e)=b_{k_-}(\delta_{e'})`$, and for every $`g\in\prod_\tau\mathrm{GL}(n,R)`$

```math
S_{k_-}\bigl((g_\tau^{-\mathsf T})_\tau\bigr)\,j=D(g)\,j\,S_{\kappa'}(g),\qquad D(g)=\prod_{\tau\in\Phi}\det(g_\tau)^{-\sum_{1\le i< r}k_{-,\tau}(i)}. \qquad\text{(4)}
```

Here $`\delta_f`$ is the [indicator array](../definitions/grh_perm_array.md) with entry $`1`$ in row $`(\tau,a)`$ and column $`c`$ exactly when $`c=f(a)`$.

**Step 6 (the embedding).** Define the integer matrix

```math
M=(\mathrm{Id}_{I_{k_+}}\otimes J)\,C,
```

with rows indexed by $`I_{k_+}\times I_{k_-}`$ and columns by $`I_\mu`$. Since $`\mathbb Z\to R`$ is a ring homomorphism, entrywise casting commutes with products and Kronecker products, so $`M_R=(\mathrm{Id}\otimes j)C_R`$ for every ring $`R`$. We verify the four requirements of a [mixed Cartan embedding](../definitions/grh_mixed_cartan_embedding.md).

*Left inverse.* Put $`L'=L(\mathrm{Id}\otimes J')`$, with $`L`$ from Step 2. Then $`L'M=L(\mathrm{Id}\otimes J'J)C=LC=\mathrm{Id}_{I_\mu}`$.

*Gram identity.* By the Kronecker rules, Step 5 and Step 3,

```math
M^{\mathsf T}(G_{k_+}\otimes G_{k_-})M=C^{\mathsf T}(\mathrm{Id}\otimes J^{\mathsf T})(G_{k_+}\otimes G_{k_-})(\mathrm{Id}\otimes J)C=C^{\mathsf T}(G_{k_+}\otimes J^{\mathsf T}G_{k_-}J)C=C^{\mathsf T}(G_{k_+}\otimes G_{\kappa'})C=G_\mu.
```

*Evaluation identity.* Let $`R`$ be a field of characteristic zero. In the notation of the definition, $`v_{\lambda,R}(p_1)=b_\lambda(\delta_e)`$, since $`p_1(\iota(a))=\iota(a)=e(a)`$, and $`v_{\lambda,R}(p_{w_0})=b_\lambda(\delta_{e'})`$, since $`p_{w_0}(\iota(a))=r-1-\iota(a)=e'(a)`$. By (1) and Step 5,

```math
M_R\,v_{\mu,R}(p_1)=(\mathrm{Id}\otimes j)\bigl(b_{k_+}(\delta_e)\otimes b_{\kappa'}(\delta_e)\bigr)=b_{k_+}(\delta_e)\otimes j\,b_{\kappa'}(\delta_e)=v_{k_+,R}(p_1)\otimes v_{k_-,R}(p_{w_0}),
```

whose $`(a,b)`$ coordinate is $`v_{k_+,R}(p_1)_a\,v_{k_-,R}(p_{w_0})_b`$.

*Intertwining identity.* Let $`R`$ be a field of characteristic zero, $`g\in\prod_\tau\mathrm{GL}(n,R)`$ and $`v\in R^{I_\mu}`$. The bracket on the left of the required identity is $`D(g)S_\mu(g)v`$, with $`D(g)`$ as in (4); this is the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) with exponents $`-\sum_{1\le i< r}k_{-,\tau}(i)`$. By (3), the mixed-product rule and (4),

```math
\begin{aligned}
M_R\bigl(D(g)S_\mu(g)v\bigr)&=D(g)(\mathrm{Id}\otimes j)\bigl(S_{k_+}(g)\otimes S_{\kappa'}(g)\bigr)C_Rv
=\bigl(S_{k_+}(g)\otimes D(g)\,j\,S_{\kappa'}(g)\bigr)C_Rv\\
&=\bigl(S_{k_+}(g)\otimes S_{k_-}((g_\tau^{-\mathsf T})_\tau)\,j\bigr)C_Rv
=\bigl(S_{k_+}(g)\otimes S_{k_-}((g_\tau^{-\mathsf T})_\tau)\bigr)M_Rv.
\end{aligned}
```

Thus $`M`$ is a mixed Cartan embedding for $`(k_+,k_-,\mu)=(k_+,k_-,\mathrm{mix}(k_+,k_-))`$, which proves the statement. $`\square`$

## Formalization

```lean
/-- Duality for Weyl lattices: for all column counts kp and km, a map `PolyRep.MixedCartanEmbedding`
exists from the lattice with column counts kp_τ(i) + km_τ(|n| − i) to Δ_kp ⊗ Δ_km, that is, an
equivariant integral isometry with integral left inverse sending ev₁ to ev₁ ⊗ ev_{w₀}. -/
lemma nonempty_mixedCartanEmbedding :
  Nonempty (MixedCartanEmbedding n kp km (mixedWeight n kp km))
```
