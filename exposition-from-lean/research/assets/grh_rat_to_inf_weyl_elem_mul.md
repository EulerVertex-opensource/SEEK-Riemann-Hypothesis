---
type: lemma
title: "Archimedean rescaling of left multiplication by a Weyl element"
status: draft
source:
  kind: note
depends_on: [grh_rat_to_inf_apply, grh_varpi_ne_zero, grh_coe_kappa]
uses_definitions: [grh_rat_to_inf, grh_weyl_elem, grh_unit_or_one, grh_frame_scale_sq, grh_fi_level, grh_weyl_on, grh_basis_scale, grh_shape_2, grh_filling_2, grh_filling_g_2, grh_filling_kappa, grh_filling_g]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.ratToInf_weylElem_mul"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "71-74"
  statement_hash: "af05de532494"
  proof_hash: "4f1b2a5db75f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md) with $`\rho=\varrho`$ hyperbolic pairs, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, with level $`N`$. The [group](../definitions/grh_filling_g_2.md) $`G_S(E)`$ is the unitary group over $`E`$ of the form with these hyperbolic pairs, the identity Gram matrix on $`X_0`$, and Gram entry $`-N`$ on $`z`$, that is, with middle block $`T_N=\mathrm{diag}(I_\kappa,-N)`$. Write $`R_v(\gamma)=(\gamma_\infty)_v`$ for the $`v`$-component of the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) $`\gamma\mapsto\gamma_\infty`$, with values in the complex unitary group $`G_1`$ of the corresponding form with Gram entry $`-1`$ on $`z`$, that is, with middle block $`T_1=\mathrm{diag}(I_\kappa,-1)`$.

For a sequence of units $`u`$ and a middle block $`T\in\{T_N,T_1\}`$, write $`w_{T,\rho}(u)`$ for the [Weyl element](../definitions/grh_weyl_elem.md) of length $`\rho`$ in the corresponding group. With indices starting at zero, it sends $`e_a`$ to $`u(a)e_a^*`$ and $`e_a^*`$ to $`(u(a)^*)^{-1}e_a`$ for $`0\le a<\rho`$, where the star on scalars denotes the field involution. It fixes the middle basis $`X_0\oplus\langle z\rangle`$.

For every $`\sigma\in G_S(E)`$, every $`p:\mathbb N\to E^\times`$, and every infinite place $`v`$ of $`E`$, define $`q_v:\mathbb N\to\mathbb C^\times`$ by

```math
q_v(i)=\mathrm{unit}\!\left(\frac{\kappa_v^{2\max(\rho-i,0)}}{N}\,\Phi_v(p(i))\right),\qquad \kappa_v\in\mathbb R.
```

Here $`\kappa_v`$ is the [real frame parameter](../definitions/grh_filling_kappa.md) of $`S`$ at $`v`$, the real factor $`\kappa_v^{2\max(\rho-i,0)}/N`$ is the [squared frame scale](../definitions/grh_frame_scale_sq.md) at $`(S,v,i)`$ viewed in $`\mathbb C`$ (which equals $`\lambda_v(e_i)^2`$ for every $`i<\rho`$), and $`\Phi_v`$ is applied to the underlying field element of $`p(i)`$. The [unit lift](../definitions/grh_unit_or_one.md) $`\mathrm{unit}(c)`$ is the complex unit with value $`c`$ if $`c\ne0`$, and the unit $`1`$ if $`c=0`$. Then

```math
R_v\bigl(w_{T_N,\rho}(p)\sigma\bigr)=w_{T_1,\rho}(q_v)\,R_v(\sigma).
```

## Proof

Evaluation at $`v`$ preserves pointwise multiplication, so since $`\gamma\mapsto\gamma_\infty`$ is a monoid homomorphism, $`R_v(w_{T_N,\rho}(p)\sigma)=R_v(w_{T_N,\rho}(p))R_v(\sigma)`$. It suffices to compute the first factor.

First we show that $`\kappa_v\ne0`$. By [nonvanishing of the different generator](grh_varpi_ne_zero.md), the different generator $`\varpi\in\mathcal O_E`$ of $`S`$ is nonzero in $`E`$; since $`\Phi_v:E\hookrightarrow\mathbb C`$ is an injective ring homomorphism, $`\Phi_v(\varpi)\ne0`$. Moreover, the filling datum satisfies $`\varpi^*=-\varpi`$, so by the [complex expression for the real scalar](grh_coe_kappa.md) (reflecting that $`\Phi_v`$ intertwines CM conjugation with complex conjugation, making $`\Phi_v(\varpi)`$ purely imaginary), the real number $`\kappa_v`$ viewed in $`\mathbb C`$ equals

```math
\kappa_v=\frac{g\,\Phi_v(\varpi)}{2\pi i},
```

where $`g=g_0g_1`$ is the [product of the two level primes](../definitions/grh_filling_g.md) of $`S`$. Since $`g_0`$ and $`g_1`$ are prime, $`g=g_0g_1>0`$ is nonzero in $`\mathbb C`$, and $`2\pi i\ne0`$. Thus $`\kappa_v`$ is a quotient of nonzero complex numbers, so $`\kappa_v\ne0`$ in $`\mathbb C`$ and hence $`\kappa_v\ne0`$ in $`\mathbb R`$.

For $`a\in\mathbb N`$, put $`s_a=\kappa_v^{\max(\rho-a,0)}/\sqrt N\in\mathbb R`$. Since $`\kappa_v\ne0`$ and $`N`$ is prime by the defining requirements of the filling datum (so $`\sqrt N>0`$), all $`s_a`$ are nonzero. By the definition of the [normalized basis scales](../definitions/grh_basis_scale.md) $`\lambda_v`$, the diagonal matrix $`D_v`$ of basis scales has entries $`s_a`$ on $`e_a`$, $`s_a^{-1}`$ on $`e_a^*`$, $`1`$ on the basis of $`X_0`$, and $`s_\rho=1/\sqrt N`$ on $`z`$. These real entries are viewed in $`\mathbb C`$. The [entry formula for the rational-to-archimedean map](grh_rat_to_inf_apply.md) multiplies the embedded $`(i,j)`$ entry by the scale at $`j`$ divided by the scale at $`i`$. Thus for $`A\in G_S(E)`$, the underlying matrix of $`R_v(A)`$ is $`D_v^{-1}\Phi_v(A)D_v`$, with $`\Phi_v`$ applied entrywise.

For each $`a<\rho`$, the two hyperbolic indices have floor $`a`$. Their [levels](../definitions/grh_fi_level.md) are $`a`$ and $`2\rho-a`$, respectively, with $`a<\rho`$ and $`2\rho-a\ge\rho`$. By the definition of the [Weyl isometry on selected hyperbolic pairs](../definitions/grh_weyl_on.md), this gives the two coefficients in the action stated above. The floors of the $`X_0`$ and $`z`$ indices are $`\rho+1`$ and $`\rho`$, so every middle basis vector is fixed. Put $`c_a=\Phi_v(p(a))`$. A unital ring homomorphism sends a unit and its inverse to mutual inverses, so $`c_a\ne0`$. Also, since complex embeddings preserve CM conjugation, $`\Phi_v(p(a)^*)=\overline{c_a}`$. Consequently $`\Phi_v(w_{T_N,\rho}(p))`$ sends $`e_a`$ to $`c_a e_a^*`$ and $`e_a^*`$ to $`\overline{c_a}^{-1}e_a`$.

Conjugating by the basis scales gives

```math
D_v^{-1}\Phi_v(w_{T_N,\rho}(p))D_v(e_a)=s_a^2c_a e_a^*,\qquad D_v^{-1}\Phi_v(w_{T_N,\rho}(p))D_v(e_a^*)=s_a^{-2}\overline{c_a}^{-1}e_a.
```

For each $`a<\rho`$, squaring the formula for $`s_a`$ and using $`(\sqrt N)^2=N`$ gives $`s_a^2=\kappa_v^{2\max(\rho-a,0)}/N`$, which is the squared frame scale at $`(S,v,a)`$ and equals $`\lambda_v(e_a)^2`$ (the squared frame scale itself is defined for all $`i\in\mathbb N`$, whereas $`e_i`$ exists only for $`i<\rho`$, which are the only indices used in the action of $`w_{T_1,\rho}(q_v)`$). Since $`s_a^2c_a\ne0`$, the unit lift $`q_v(a)`$ has underlying complex value $`s_a^2c_a`$, matching the coefficient on the first column of the pair. Since $`s_a`$ is real, the second coefficient is $`(\overline{q_v(a)})^{-1}`$. On each middle basis vector the two diagonal factors cancel because the embedded Weyl element fixes that vector. The two matrices therefore agree on the entire basis, giving $`R_v(w_{T_N,\rho}(p))=w_{T_1,\rho}(q_v)`$ in $`G_1`$. Multiplying on the right by $`R_v(\sigma)`$ proves the identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L71-L74)

```lean
lemma ratToInf_weylElem_mul {σ p} v : S.ratToInf (weylElem 𝔰.ϱ p * σ) v = weylElem 𝔰.ϱ (fun i ↦
  unitOrOne (S.frameScaleSq v i * Φ v (p i))) * S.ratToInf σ v := by simp; ext i (_ | (_ | _) | _)
  <;> simp [weylElem, weylOn, FI.level, basisScale, frameScaleSq, unitOrOne, two_mul,
  pow_add, Nat.add_sub_assoc] <;> split <;> simp [field, ← Complex.ofReal_pow, *]
```
