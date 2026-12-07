---
type: lemma
title: "Spherical Hecke transfer under finite adelic equivariance"
status: draft
source:
  kind: note
depends_on: [grh_hecke_poly_op_eq_sum, grh_pair_weil_eq_smul_of_proj_on_eq, grh_sum_hecke_poly_coeff_smul_pair_weil, grh_smul_name, grh_det_of_supported_on, grh_det_on_eq_prod]
uses_definitions: [grh_pair_weil, grh_hecke_poly_op, grh_trivial_hecke, grh_frob_value, grh_residue_datum, grh_at_unif, grh_weil_data, grh_proj_on, grh_name, grh_basic_coset_rep, grh_hecke_poly_coeff, grh_det_on_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hecke_transfer_of_equivariant"
  module: "Lib.Weil.Unramified.HeckeTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeTransfer.lean"
  lines: "86-96"
  statement_hash: "8e502a4fa288"
  proof_hash: "5a4644359f67"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,m`$ be finite index sets of cardinalities $`N,M`$, let $`w`$ be a finite place of $`E`$, and let $`W`$ be a complex vector space. Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group $`U(1)`$ that are trivial on its rational points. Suppose $`k\in\mathbb N`$, $`M=N+k`$, and the finite parts of the base-change characters $`x\mapsto a(x/\bar x)`$ and $`x\mapsto b(x/\bar x)`$ are trivial on the local units embedded at $`w`$. Assume $`w`$ is split, so its conjugate $`\bar w`$ differs from $`w`$.

Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$, with splitting character $`\upsilon`$. Let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign vectors, and let $`S`$ and $`T`$ be the corresponding framed Hermitian spaces. Their adelic frames give the Gram matrices $`\mathrm{diag}(s)`$ and $`\mathrm{diag}(t)`$ at the infinite places and the identity at the finite places. Put $`V=\mathrm{Hom}(S,T)`$. Let $`f\in\mathcal S(V)`$, the complex Weil model of $`V`$, satisfy $`P^{\{w\}}_Vf=f`$, where $`P^{\{w\}}_V`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md) that averages the finite Heisenberg operators over the standard lattice with mass one, retaining the components at $`w,\bar w`$ in the Heisenberg argument.

Let $`\Lambda:\mathcal S(V)\to W`$ be complex-linear, and let $`\pi`$ and $`\rho`$ be representations on $`W`$ of $`G_f(E,n)`$ and $`G_f(E,m)`$, respectively. Here $`G_f(E,I)`$ is the unitary group of the identity form on finite adelic vectors indexed by $`I`$. Write $`\Omega(g,h)=\omega_{a,b}((1,g),(1,h))`$ for the [determinant-twisted Weil action](../definitions/grh_pair_weil.md) on $`\mathcal S(V)`$ with archimedean components set to the identity. Suppose that for every $`g\in G_f(E,n)`$ and $`h\in G_f(E,m)`$,
```math
\Lambda(\Omega(g,h)f)=\pi(g)\bigl(\rho(h)\Lambda(f)\bigr).
```

Write $`q=|k_w|`$ for the residue-field cardinality. For a unitary Hecke character $`\chi`$, write $`\chi(\varpi_w)`$ for its [value at the chosen uniformizer](../definitions/grh_at_unif.md), that is, at the idele with the chosen uniformizer $`\varpi_w`$ at $`w`$ and component $`1`$ elsewhere. For a character $`c`$ of $`U(1)`$ and $`d\in\mathbb N`$, put $`\chi_{c,d}(x)=c(x/\bar x)\upsilon(x)^{-d}`$. Set
```math
A=\chi_{a,N}(\varpi_w)(\sqrt q)^N,
\qquad B=\chi_{b,M}(\varpi_w)(\sqrt q)^M,
```
with the positive real square root included in $`\mathbb C`$; these are the [Frobenius values](../definitions/grh_frob_value.md) $`q^{N/2}\chi_{a,N}(\varpi_w)`$ and $`q^{M/2}\chi_{b,M}(\varpi_w)`$. For a representation $`\sigma`$ indexed by $`I`$ and a split place $`u`$, write $`\mathcal H_{\sigma,u}(Z)`$ for the [Hecke polynomial as an operator](../definitions/grh_hecke_poly_op.md). On spherical vectors it is the sum of the double-coset operators of $`\mathrm{diag}(\varpi_u1_j,1)`$, acting through the split embedding, with coefficients $`(-Z)^j|k_u|^{\binom j2}`$ for $`0\le j\le |I|`$.

Then $`v=\Lambda(f)`$ is fixed by the subgroups $`K_{n,w}`$ for $`\pi`$ and $`K_{m,w}`$ for $`\rho`$, where $`K_{I,w}`$, the integral subgroup supported at $`w`$ and $`\bar w`$, consists of the elements in $`G_f(E,I)`$ that stabilize the standard integral lattice and are the identity away from $`w,\bar w`$. For every $`X\in\mathbb C`$,
```math
\mathcal H_{\rho,w}(X)v=
\left(\prod_{\ell=0}^{k-1}(1-q^\ell AX)\right)
\mathcal H_{\pi,\bar w}\!\left(\frac{q^k A}{B}X\right)v.
```
The product is $`1`$ when $`k=0`$.

## Proof

For $`g\in K_{n,w}`$ and $`h\in K_{m,w}`$, [the scalar action of the pair Weil representation on vectors fixed by the finite-place projection](grh_pair_weil_eq_smul_of_proj_on_eq.md), applied to $`\{w\}`$ and the hypothesis $`P^{\{w\}}_Vf=f`$, gives
```math
\Omega(g,h)f=a(\det(1,h))\,b(\det(1,g))^{-1}f.
```
For either element $`u\in K_{I,w}`$ (taking $`(u,I)=(h,m)`$ or $`(g,n)`$), let $`x=\det_{\{w\}}(u)\in\mathbb A_E^\times`$ be the [determinant idele supported](../definitions/grh_det_on_2.md) on $`\{w\}`$. By [the factorization of the determinant idele over a finite set of places](grh_det_on_eq_prod.md), $`x`$ has component $`\det(u_w)`$ at $`w`$ and component $`1`$ at every other finite or infinite place. Since $`u`$ stabilizes the standard integral lattice, both $`u_w`$ and $`u_w^{-1}`$ have entries in $`\mathcal O_w`$, so $`\det(u_w)\in\mathcal O_w^\times`$ is a local unit at $`w`$. Because $`w`$ is split ($`\{w\}\cap\{\bar w\}=\varnothing`$) and $`u`$ is the identity away from $`w,\bar w`$, [the determinant of a finite adelic unitary element supported on conjugate pairs](grh_det_of_supported_on.md) gives $`\det(1,u)=x/\bar x`$ in the norm-one adelic group (unitarity forces the $`\bar w`$-component of $`\det(1,u)`$ to be $`\overline{\det(u_w)}^{-1}`$, while every component outside $`\{w,\bar w\}`$ is $`1`$). Therefore, for $`c\in\{a,b\}`$, $`c(\det(1,u))=c(x/\bar x)`$ is the value of the finite part of the base-change character of $`c`$ at the local unit $`\det(u_w)`$ embedded at $`w`$, which equals $`1`$ by hypothesis. Applying this to $`(c,u,I)=(a,h,m)`$ and $`(b,g,n)`$ gives $`a(\det(1,h))=1`$ and $`b(\det(1,g))=1`$. Thus $`\Omega(g,h)f=f`$ for all $`g\in K_{n,w}`$ and $`h\in K_{m,w}`$. Taking $`h=1\in K_{m,w}`$ in equivariance gives $`\pi(g)v=v`$, and taking $`g=1\in K_{n,w}`$ gives $`\rho(h)v=v`$. Hence $`v`$ is fixed by $`K_{n,w}`$ for $`\pi`$ and by $`K_{m,w}`$ for $`\rho`$, which means precisely that $`v`$ is spherical at $`w`$ for both representations.

For a natural number $`d`$ and $`Z\in\mathbb C`$, write $`T_d(Z)=\prod_{0\le j< d}(1-q^jZ)`$ for the [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md). Define a function $`\Psi_d(Z)`$ on the finite adelic matrices with rows indexed by $`m`$ and columns indexed by $`n`$. It is zero if any entry is nonintegral at $`w`$. On a matrix $`y`$ integral at $`w`$, its value is $`T_{\max(d-r,0)}(Z)`$, where $`r=\mathrm{rank}_{k_w}(\overline y)`$ and $`\overline y`$ is the reduction of the matrix at $`w`$. This is the [residue datum](../definitions/grh_residue_datum.md) used in [the Hecke polynomial sums on the two factors of the Weil representation](grh_sum_hecke_poly_coeff_smul_pair_weil.md), with the truncated subtraction made explicit. Put $`L(\Psi)=\Lambda\bigl(\mathcal N_{\{w\}}(\Psi)f\bigr)`$, where $`\mathcal N_{\{w\}}`$ is the [naming map](../definitions/grh_name.md). This map is complex-linear by the linearity of the naming map, evaluation at the fixed vector $`f`$, and $`\Lambda`$.

For a subspace $`U\le k_w^m`$ or $`U\le k_w^n`$, let $`g_U`$ be its [basic coset representative](../definitions/grh_basic_coset_rep.md) at $`w`$. Write $`\iota_w`$ for the split-place embedding, in the appropriate size, and $`c_Z(U)=(-Z)^{\dim U}q^{\binom{\dim U}{2}}`$ for the [Hecke polynomial coefficient](../definitions/grh_hecke_poly_coeff.md). The conjugate place $`\bar w`$ is also split. Applying the two expansions of [the subspace-sum formulas for the Hecke polynomials at conjugate split places](grh_hecke_poly_op_eq_sum.md) to the fixed vector $`v`$, then using equivariance on each term and moving the finite sums through $`\Lambda`$, gives, for all $`X,Y\in\mathbb C`$,
```math
\begin{aligned}
\mathcal H_{\rho,w}(X)v
&=\sum_{U\le k_w^m}c_X(U)\,\rho\bigl(\iota_w(g_U^{\mathsf T})\bigr)v\\
&=\Lambda\!\left(\sum_{U\le k_w^m}c_X(U)\,\Omega\bigl(1,\iota_w(g_U^{\mathsf T})\bigr)f\right),\\
\mathcal H_{\pi,\bar w}(Y)v
&=\sum_{U\le k_w^n}c_Y(U)\,\pi\bigl(\iota_w(g_U^{-1})\bigr)v\\
&=\Lambda\!\left(\sum_{U\le k_w^n}c_Y(U)\,\Omega\bigl(\iota_w(g_U^{-1}),1\bigr)f\right).
\end{aligned}
```
In particular, the expansion at $`\bar w`$ uses inverse representatives embedded at $`w`$. The two identities of [the Hecke polynomial sums on the Weil representation](grh_sum_hecke_poly_coeff_smul_pair_weil.md) evaluate the Weil sums inside $`\Lambda`$. Since their arguments are $`XA`$ and $`YB`$, respectively, they give
```math
\mathcal H_{\rho,w}(X)v=L(\Psi_M(AX)),
\qquad \mathcal H_{\pi,\bar w}(Y)v=L(\Psi_N(BY)).
```

By the bounds on the residue field size, $`q>0`$. The character value in $`B`$ is a complex unit, so $`B\ne0`$. Fix $`X\in\mathbb C`$ and set $`Y=(q^k A/B)X`$, giving $`BY=q^k AX`$. On an integral matrix $`y`$, the residue matrix has $`N`$ columns, so its rank $`r`$ satisfies $`r\le N`$. Hence $`M-r=k+(N-r)`$, with both subtractions agreeing with the ordinary nonnegative differences. Splitting the product for $`T_{M-r}(AX)`$ at the index $`k`$ and writing each index in the second part as $`k+j`$ yields
```math
T_{M-r}(AX)
=T_k(AX)\prod_{0\le j< N-r}(1-q^{k+j}AX)
=T_k(AX)T_{N-r}(BY).
```
Both residue functions vanish on matrices with a nonintegral entry at $`w`$. Thus the pointwise identity $`\Psi_M(AX)=T_k(AX)\Psi_N(BY)`$ holds on the entire domain. Applying $`L`$, using [the compatibility of the naming map with complex scalar multiplication](grh_smul_name.md) and the complex-linearity of $`\Lambda`$, gives the claimed operator identity for this $`X`$, and $`X`$ was arbitrary.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeTransfer.lean#L86-L96)

```lean
/-- Hecke transfer: w split, ranks n of S, n + k of T, a, b unramified and f the vacuum at w, Λ
linear, Λ(ω(g,h)f) = π(g)ρ(h)Λf for finite g, h. Then Λf is K_w-fixed for π and ρ, and
P_w^ρ(X)Λf = ∏_{l<k}(1 − q^{l+n/2}χ_S(w)X)·P_{w̄}^π(q^{k/2}χ_Sχ_T⁻¹(w)X)Λf.

Known result: Commutativity of the spherical Hecke algebra of GL_n; Eichler commutation relation. -/
lemma hecke_transfer_of_equivariant (Λ : _ →ₗ[ℂ] W) π ρ (hΛ : ∀ g h,
  Λ (pairWeil S T a b ((1, g), 1, h) f) = π g (ρ h (Λ f))) : Λ f ∈ sphericalAt π w ∧
  Λ f ∈ sphericalAt ρ w ∧ ∀ X, heckePolyOp ρ hw X (Λ f) = trivialHecke w.q k (a.frobValue n w * X) •
  heckePolyOp π hw.star (w.q ^ k * a.frobValue n w / b.frobValue m w * X) (Λ f) := by
  simp [heckePolyOp_eq_sum, *, -hΛ, -map_inv, -map_smul, ← by simpa using And.intro (hΛ · 1) (hΛ 1),
    ← Prod.mk_one_one, pairWeil_eq_smul_of_projOn_eq {w}, det_maxCompactAt_eq_one _
    hw, -LinearMap.map_smulₛₗ, ← map_sum, sum_heckePolyCoeff_smul_pairWeil, smul_name,
    ← LinearMap.map_smul_of_tower]
  congr!
  simp [funext_iff, residueDatum, add_comm, prod_range_add, Nat.add_sub_assoc, rank_le_card_width]
  congr! 4 <;> simp [frobValue, atUnif, field, pow_add]
```
