---
type: lemma
title: "l-adic bound for the compressed Gram determinant from a denominator bound"
status: draft
source:
  kind: note
depends_on: [grh_exists_mul_mem_integral_above, grh_gram_form_map_weight_rep, grh_gram_form_apply, grh_weyl_gram_mul_fock_pairing, grh_weyl_gram_is_symm, grh_weyl_gauge_emb_fin, grh_weyl_gauge_le_one_iff, grh_card_row_index, grh_exists_comparison_forms, grh_conj_gram_form, grh_exists_auerbach]
uses_definitions: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_aux_pair, grh_form_v, grh_is_tested, grh_data_e0, grh_denominator_le, grh_integral_forms, grh_weyl_gauge, grh_weyl_gram, grh_weyl_index, grh_hook_number, grh_prime_padic_iso, grh_gram_form, grh_weyl_gram_over, grh_weight_rep, grh_emb_fin, grh_std_space_2, grh_nabla_basis, grh_row_index, lib_fischer_pairing, grh_compressed_gram_op, grh_complex_to_cp, grh_small_classes, grh_tables, grh_small_hook_number, grh_fock_pairing, grh_untwisted_aux_pair]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.norm_det_compressedGramOp_padic_le"
  module: "New.Rows.LiftVolumeHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LiftVolumeHeight.lean"
  lines: "47-70"
---

## Statement

Let $`P`$ be a parameter object, $`D`$ an admissible datum over $`P`$, $`j\in J_{\mathrm{lift}}`$, and $`\vartheta\in \mathrm{Twist}`$. Put

```math
O=O_D(\vartheta,j),\qquad V=\mathcal F_V(O),\qquad T=\mathrm{Tables}_D(j),
```

where $`T`$ is the finite Hilbert direct sum of copies of $`X^{\mathrm{sm}}(j)`$ indexed by $`B=\mathcal A_j\times \mathcal C^\circ`$, with member index set $`\mathcal A_j`$ at $`j`$ and small class set $`\mathcal C^\circ`$, whose chosen finite adelic representatives are $`g_c`$. These spaces carry their specified complex inner products. Let $`g:T\to V`$ be complex-linear, let $`L\subseteq V`$ be a complex subspace, and let $`\beta\in\mathbb R`$. Write $`g^*`$ for the adjoint, $`P_L:V\to L`$ for orthogonal projection, and $`n=\dim_{\mathbb C}L`$.

Use the integral-form submodules $`I_\phi=\mathcal A_{\kappa_O,e_O}^{\mathrm{int}}(\phi)`$ of $`V`$, with weight $`\kappa_O`$ and determinant exponent $`e_O`$ from $`O`$, and, with $`\vartheta_{\mathrm{tame}}`$ denoting the underlying tame character of $`\vartheta`$, define the testing predicate

```math
\mathcal T(v):=\mathrm{is\,tested}_{O_D(\vartheta_{\mathrm{tame}},j)}({e^{\mathrm{good}}}_0,L^\perp,v).
```

Here $`{e^{\mathrm{good}}}_0=\sum_{c\in \mathcal T^{\mathrm{good}}}e^{\otimes}(I_{Y_0},c)`$ with $`I_{Y_0}`$ the basis index set of the initial row Hermitian space of $`D`$. Assume, in order, that

```math
\forall z\in L,\quad g^*z=0\Longrightarrow z=0,
\qquad
\forall z\in L,\quad \mathcal T(gg^*z).
```

Let $`\iota=(p,\sigma)`$ consist of a prime $`p`$ and a field isomorphism $`\sigma:\mathbb C\simeq\overline{\mathbb Q}_p`$ into the fixed algebraic closure of $`\mathbb Q_p`$. A $`p`$-adic place $`\phi`$ means a ring homomorphism $`\phi:\mathbb C\to\mathbb C_p`$. Set $`\phi_\sigma=j_{\mathrm{comp}}(\sigma)`$.

Put $`\kappa=k^-_{O_{\bullet,1}(j)}`$ and let $`\Gamma_\psi(q,\xi)`$ denote $`\mathrm{weyl\,gauge}`$ with weight $`\kappa`$, exponent $`0`$, and place $`\psi`$. Write $`\mathrm{conj}`$ for complex conjugation on $`\mathbb C`$ and $`a_2`$ for the small class of a block index $`a\in B`$. Assume

```math
\forall\zeta\in T\ \forall\phi:\mathbb C\to\mathbb C_p,\qquad
\left[\forall a\in B,\ \Gamma_{\phi\circ\mathrm{conj}}(g_{a_2},\overline{\zeta(a)})\le1\right]
\Longrightarrow g\zeta\in I_\phi.
```

Assume also $`\mathrm{denominator\,le}(\sigma,O,{e^{\mathrm{good}}}_0,L,\beta)`$: for every $`d\in\mathbb N`$ with $`n=d`$, and every two families $`y,y':\{0,\ldots,d-1\}\to V`$, if

```math
\forall a\ \forall\phi:\mathbb C\to\mathbb C_p,\quad y_a\in I_\phi,
\qquad
\forall b,\quad y'_b\in I_{\phi_\sigma}\ \text{and}\ \mathcal T(y'_b),
```

then

```math
\left\|\sigma\left(\det\bigl[\langle y_a,P_Ly'_b\rangle_{\mathbb C}\bigr]_{a,b<d}\right)\right\|_p
\le \exp\!\left(d\bigl(|I_{Y_0}|\,\beta\bigr)\right).
```

In this formula the projected vector is viewed in $`V`$ when taking its inner product.

Define

```math
k=H^\circ(j)
=H_{\mathrm{hook}}\bigl(\kappa,(|\mathcal I^\circ|)_\tau\bigr),
\qquad C:L\to L,\quad C(z)=kP_L(gg^*z).
```

Here $`(|\mathcal I^\circ|)_\tau`$ is the rank family of the small index set, indexed by the infinite places $`\tau`$. Then

```math
\left\|\sigma(\det_{\mathbb C}C)\right\|_p
\le \exp\!\left(n(r_D\,\beta)\right).
```

No sign restriction on $`\beta`$ or positive-dimension hypothesis on $`L`$ is imposed.

## Proof

The tables $`T`$ and the auxiliary target $`V`$ are finite-dimensional by the double-coset and finite-factor arguments in the proof of Lemma 6.12 of the paper. On $`V`$, use the index-normalized twisted Weyl pairing on level forms at the identity automorphism, as in [Definition A.532](../definitions/grh_denominator_le.md). Thus $`g^*`$ and $`P_L`$ exist and $`L`$ is finite-dimensional. If $`n=0`$, the determinant is $`1`$ and the bound reads $`1\le1`$. If $`n>0`$ and $`k=0`$, then $`C=0`$, so the determinant is $`0`$ and the bound follows from positivity of the exponential. Assume $`n>0`$ and $`k\ne0`$.

Put $`E=E_D`$, let $`I`$ be the Weyl index set for the constant row family $`\mathcal I^\circ`$ and weight $`\kappa`$, and write $`G`$ for its Weyl Gram matrix over $`\mathbb C`$. Each block is $`\mathbb C^I`$ with inner product $`\langle u,v\rangle_G=u^*Gv`$, conjugate-linear in the first variable. The inner product on $`T`$ is the sum of these pairings by [Definition A.446](../definitions/grh_tables.md).

The small definite space $`V^\circ=I_{\mathcal I^\circ}`$ underlying the classes at the principal level given by the square of the conjugate generator has identity adelic frame by [Definition A.121](../definitions/grh_std_space_2.md). Write $`\rho=\rho^{V^\circ}_{\kappa,0}`$. The weight representation preserves identity and multiplication, so $`\rho(\delta^{-1})=\rho(\delta)^{-1}`$. The finite embedding in this frame is $`\delta\mapsto\delta_f`$. Let $`K_p`$ be the subgroup of the finite adelic unitary group consisting of elements integral at every finite place above $`p`$. By weak approximation for simultaneous integrality above a prime with conjugating element $`1`$, choose $`\delta_c\in U(I_{\mathcal I^\circ})(E)`$ for each small class $`c`$ such that

```math
q_c=(\delta_c)_f g_c\in K_p.
```

For $`u,v\in I`$, put $`F_{uv}=\langle b_u^{\mathrm{Weyl}},b_v^{\mathrm{Weyl}}\rangle_{F,\mathbb Z}`$. These entries are integers. With $`N_\tau=|\mathcal I^\circ|`$, the highest polynomial defining $`H_{\kappa,N}`$ is the product of leading minors in the definition of $`H^\circ(j)`$ ([Definition A.444](../definitions/grh_small_hook_number.md)). Both hook numbers are its Fock self-pairing. The identity for the product of the Weyl Gram and Fock pairing matrices therefore gives, after mapping the integer entries to $`\mathbb C`$,

```math
GF=k\,\mathrm{Id}_{\mathbb C^I}.
```

For $`a\in B`$ and $`i\in I`$, define $`f_{a,i}\in T`$ by

```math
f_{a,i}(b)=\overline{\rho(\delta_{b_2}^{-1})\!\left(\overline{\mathbf 1_{b=a}F_{\bullet i}}\right)}.
```

Vector conjugation is coordinatewise. Each block is a vector in $`\mathbb C^I`$, so this defines a table. Only block $`a`$ contributes to the pairing with $`\zeta`$. Set $`\delta=\delta_{a_2}`$, $`w=\overline{\zeta(a)}`$, $`u=\rho(\delta^{-1})F_{\bullet i}`$, and $`x=\rho(\delta)w`$. The entries of $`F_{\bullet i}`$ are real, so the contributing block is $`\bar u`$. By conjugate symmetry of the Weyl Gram form and Gram form invariance after applying a complex ring endomorphism to weight coordinates, applied with complex conjugation, we have

```math
\langle f_{a,i},\zeta\rangle_{\mathbb C}
=\overline{\langle\bar w,\bar u\rangle_G}
=\overline{\langle\bar x,F_{\bullet i}\rangle_G}.
```

Here $`\rho(\delta)u=F_{\bullet i}`$. Evaluating the complex Weyl Gram form gives $`\langle\bar x,F_{\bullet i}\rangle_G=\sum_{v\in I}x_v(GF)_{vi}=kx_i`$. Since $`k`$ is real,

```math
\langle f_{a,i},\zeta\rangle_{\mathbb C}
=k\,\overline{\bigl(\rho(\delta_{a_2})\overline{\zeta(a)}\bigr)_i}.
\qquad\text{(1)}
```

Define the complex-linear functional $`\ell_{a,i}(v)=\langle f_{a,i},g^*v\rangle_{\mathbb C}`$ on $`L`$. If every $`\ell_{a,i}`$ vanishes at $`v`$, then (1) and $`k\ne0`$ give $`\rho(\delta_{a_2})\overline{(g^*v)(a)}=0`$ for each block $`a`$. Invertibility of $`\rho(\delta_{a_2})`$ and injectivity of conjugation give $`g^*v=0`$. The first hypothesis then gives $`v=0`$.

The index set $`B\times I`$ is finite and hence compact with its discrete topology. For each fixed $`v\in L`$, the map $`(u,i)\mapsto\phi_\sigma(\ell_{u,i}(v))`$ to $`\mathbb C_p`$ is continuous. Apply Auerbach's lemma for a compact family of linear forms to a basis of $`L`$ and this separating family with the place $`\phi_\sigma`$. It yields a basis $`(z_b)_{b<n}`$ and indices $`c(a)\in B\times I`$ for $`a<n`$ with

```math
z_a^*=\ell_{c(a)},\qquad
\bigl\|\phi_\sigma(\ell_{u,i}(z_b))\bigr\|_p\le1
\quad\text{for all }(u,i)\in B\times I,\ b<n,
\qquad\text{(2)}
```

where $`z_a^*`$ denotes the corresponding coordinate functional.

Set $`y_a=gf_{c(a)}`$ and $`y'_b=gg^*(kz_b)`$. For any $`p`$-adic place $`\phi`$, the map $`\phi\circ\mathrm{conj}`$ is again unital. By invariance of the Weyl gauge under the diagonal action of the rational unitary group, applied with $`\delta_{u_2}`$, the gauge of $`\overline{\zeta(u)}`$ at $`g_{u_2}`$ equals the gauge of $`\rho(\delta_{u_2})\overline{\zeta(u)}`$ at $`q_{u_2}`$. Since $`q_{u_2}\in K_p`$, [Lemma A.141](grh_weyl_gauge_le_one_iff.md) makes the gauge condition for all blocks equivalent to

```math
\left\|(\phi\circ\mathrm{conj})\left(\bigl(\rho(\delta_{u_2})\overline{\zeta(u)}\bigr)_i\right)\right\|_p\le1
\quad\text{for all }(u,i)\in B\times I.
\qquad\text{(3)}
```

For $`\zeta=f_{c(a)}`$, the transformed coordinates in (3) are zero or entries of $`F`$ by the inverse law for $`\rho`$. A unital ring map sends an integer to the same integer in $`\mathbb C_p`$, whose $`p`$-adic norm is at most $`1`$. The assumed integrality implication gives $`y_a\in I_\phi`$ for every $`\phi`$.

For $`\zeta=g^*(kz_b)`$ and $`\phi=\phi_\sigma`$, linearity of $`g^*`$ and $`\rho`$ and two applications of complex conjugation to the scalar give

```math
\begin{aligned}
&(\phi_\sigma\circ\mathrm{conj})\left(\bigl(\rho(\delta_{u_2})\overline{\zeta(u)}\bigr)_i\right)\\
&\qquad=\phi_\sigma\!\left(k\,\overline{\bigl(\rho(\delta_{u_2})\overline{(g^*z_b)(u)}\bigr)_i}\right)
=\phi_\sigma(\ell_{u,i}(z_b)).
\end{aligned}
```

Its norm is at most $`1`$ by (1) and (2). The assumed integrality implication gives $`y'_b\in I_{\phi_\sigma}`$. The testing hypothesis applied to $`kz_b\in L`$ gives $`\mathcal T(y'_b)`$.

Let $`M`$ be the matrix of $`C`$ in the basis $`(z_b)`$. By linearity, $`Cz_b=P_Lgg^*(kz_b)=P_Ly'_b`$. By (2) and the adjoint identity,

```math
M_{ab}=z_a^*(Cz_b)
=\langle f_{c(a)},g^*(Cz_b)\rangle_{\mathbb C}
=\langle y_a,P_Ly'_b\rangle_{\mathbb C}.
```

Apply the denominator hypothesis with $`d=n`$ to these families. Then $`\det M=\det_{\mathbb C}C`$, and $`|I_{Y_0}|=r_D`$ by [Lemma A.312](grh_card_row_index.md). It follows that

```math
\|\sigma(\det_{\mathbb C} C)\|_p\le\exp\!\bigl(n(r_D\beta)\bigr).
```

*Results from the literature on which this result depends:* The Fischer pairing $`\langle P,F\rangle=P(\partial)F\,(0)`$ [Bargmann, *On a Hilbert space of analytic functions and an associated integral transform*, §1b, (1.2), (1.4)–(1.6), pp. 192–193].

## Formalization

```lean
include sep tst in
lemma norm_det_compressedGramOp_padic_le (ι : PrimePadicIso) (int : ∀ ζ (φ : PadicPlace ι.1),
  (∀ a, weylGauge (ι := ⟨φ.ιₚ.comp conj⟩) _ 0
  a.2.out (star (ζ a)) ≤ 1) → gl ζ ∈ integralForms φ) (h : DenominatorLe ι.2 _ D.e₀ L β) :
  ‖ι.2 (compressedGramOp (smallHookNumber j) L gl).det‖ ≤ exp (finrank ℂ L * (D.r * β))
```

Here `sep : ∀ z : L, gl.adjoint z = 0 → z = 0` and `tst : ∀ z, (D.auxPair ϑ.toTameChar j).IsTested D.e₀ Lᗮ (gl ((adjoint gl) z))` are section variables, and `compressedGramOp k L gl = k • (L.orthogonalProjectionOnto ∘ₗ gl) ∘ₗ gl.adjoint.domRestrict L`.
