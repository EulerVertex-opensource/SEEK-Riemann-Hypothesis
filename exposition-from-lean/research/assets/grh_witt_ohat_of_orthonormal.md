---
type: lemma
title: "Integral unitary transitivity on orthonormal frames over the finite adeles"
status: draft
source:
  kind: note
depends_on: [grh_is_valuation_pair_ohat, grh_smith_normal_form, grh_stably_unram_exists_is_unit_sub_star, grh_exists_fixed_orthonormal_frame]
uses_definitions: [grh_af, grh_is_valuation_pair, grh_is_profinite_ring, grh_is_tame_at_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "witt_Ohat_of_orthonormal"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "61-63"
  statement_hash: "1d3aabb25654"
  proof_hash: "ca257201ea74"
---

## Statement

Let $`E`$ be a CM number field containing a primitive root of unity of order $`5040`$, and let $`n`$ and $`k`$ be finite index sets. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, with the involution induced by CM conjugation, and let $`\widehat{\mathcal O}_E`$ be its subring of adeles integral at every finite place. Write $`M^*`$ for conjugate transpose and $`I_n`$ and $`I_k`$ for the identity matrices on the respective index sets. Let $`X,Y\in\mathrm{Mat}_{n\times k}(A)`$ satisfy

```math
X^*I_nX=I_k,\qquad Y^*I_nY=I_k,
```

and suppose all entries of $`X`$ and $`Y`$ lie in $`\widehat{\mathcal O}_E`$. Then there exists $`g\in K_f(E,n)`$ such that $`gX=Y`$, where

```math
K_f(E,n)=\{g\in\mathrm{GL}_n(A):g^*I_ng=I_n\}\cap\mathrm{GL}_n(\widehat{\mathcal O}_E),
```

with the second group viewed inside $`\mathrm{GL}_n(A)`$ via the inclusion of rings.

## Proof

At each finite place $`w`$ of $`E`$, write $`v_w`$ for the multiplicative valuation on $`E_w`$, with $`\mathcal O_w=\{x\in E_w:v_w(x)\le 1\}`$. CM conjugation induces a valuation-preserving isomorphism $`E_{\overline w}\to E_w`$, so $`v_w(\overline z_w)=v_{\overline w}(z_{\overline w})`$ for every $`z\in A`$. In particular, conjugation preserves $`\widehat{\mathcal O}_E`$ and restricts to a ring involution $`z\mapsto\overline z`$ on $`\widehat{\mathcal O}_E`$, and the inclusion $`\iota\colon\widehat{\mathcal O}_E\hookrightarrow A`$ is an injective ring homomorphism commuting with the involutions. Since all entries of $`X`$ and $`Y`$ lie in $`\widehat{\mathcal O}_E`$, there are matrices $`X_0,Y_0\in\mathrm{Mat}_{n\times k}(\widehat{\mathcal O}_E)`$ whose entrywise images under $`\iota`$ are $`X`$ and $`Y`$. Because $`\iota`$ is injective and respects the involution, the hypotheses $`X^*I_nX=I_k=Y^*I_nY`$ yield

```math
X_0^*X_0=I_k,\qquad Y_0^*Y_0=I_k
```

in $`\mathrm{Mat}_{k\times k}(\widehat{\mathcal O}_E)`$.

Set $`a_0=Y_0X_0^*`$ and $`b=X_0Y_0^*`$ in $`\mathrm{Mat}_{n\times n}(\widehat{\mathcal O}_E)`$, so that $`a_0b=Y_0Y_0^*`$ and $`ba_0=X_0X_0^*`$. For any $`c\in\mathrm{Mat}_{n\times n}(\widehat{\mathcal O}_E)`$, put

```math
a=a_0+(I_n-a_0b)\,c\,(I_n-ba_0)=Y_0X_0^*+(I_n-Y_0Y_0^*)\,c\,(I_n-X_0X_0^*).
```

Because $`(I_n-X_0X_0^*)X_0=X_0-X_0(X_0^*X_0)=0`$ and $`(I_n-Y_0Y_0^*)Y_0=Y_0-Y_0(Y_0^*Y_0)=0`$, we have

```math
aX_0=Y_0(X_0^*X_0)=Y_0,\qquad a^*Y_0=X_0(Y_0^*Y_0)=X_0.
```

We choose $`c`$ so that $`a\in\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. By [the everywhere-integral finite adeles form a valuation pair](grh_is_valuation_pair_ohat.md), $`\widehat{\mathcal O}_E\subseteq A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md); restricting the condition to elements of $`\widehat{\mathcal O}_E`$ shows that $`\widehat{\mathcal O}_E\subseteq\widehat{\mathcal O}_E`$ is also a [valuation pair](../definitions/grh_is_valuation_pair.md). Applying [Smith normal form over a valuation pair](grh_smith_normal_form.md) to $`a_0`$ over $`\widehat{\mathcal O}_E\subseteq\widehat{\mathcal O}_E`$ yields $`p,q\in\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ and a diagonal matrix $`D=\mathrm{diag}(d_i)_{i\in n}`$ with entries $`d_i\in\widehat{\mathcal O}_E`$ such that $`a_0=pDq`$. For each $`i\in n`$, let $`e_i\in\widehat{\mathcal O}_E`$ be the idempotent finite adele whose component at a finite place $`w`$ is $`1`$ if $`v_w((d_i)_w)<1`$ and $`0`$ if $`v_w((d_i)_w)=1`$. Set $`F=\mathrm{diag}(e_i)_{i\in n}`$ and take $`c=pFq`$.

Write $`B=qbp`$, $`P=DBF`$, and $`Q=FBD`$. Since $`F^2=F`$, we have $`PF=P`$, $`FQ=Q`$, and $`PQ=DBFBD`$, so

```math
p^{-1}aq^{-1}=D+(I_n-DB)F(I_n-BD)=D+F-P-Q+PQ.
```

Put $`U=(I_n+P)p^{-1}`$ and $`V=q^{-1}(I_n+Q)`$ in $`\mathrm{Mat}_{n\times n}(\widehat{\mathcal O}_E)`$. Using $`PF=P`$ and $`FQ=Q`$, direct expansion gives

```math
UaV=(I_n+P)(D+F-P-Q+PQ)(I_n+Q)=D+F+PD+DQ+PDQ-P^2-Q^2+P^2Q^2.
```

For each finite place $`w`$, let $`\pi_w\colon\widehat{\mathcal O}_E\to\kappa_w`$ be the reduction homomorphism to the residue field $`\kappa_w=\mathcal O_w/\mathfrak m_w`$, whose kernel is $`\{z\in\widehat{\mathcal O}_E:v_w(z_w)<1\}`$. For each $`i\in n`$, either $`v_w((d_i)_w)<1`$, giving $`\pi_w(d_i)=0`$ and $`\pi_w(e_i)=1`$, or $`v_w((d_i)_w)=1`$, giving $`\pi_w(d_i)\ne 0`$ and $`\pi_w(e_i)=0`$; in either case $`\pi_w(d_ie_i)=0`$ and $`\pi_w(d_i+e_i)\ne 0`$. Hence entrywise reduction maps $`DF=FD=\mathrm{diag}(d_ie_i)_{i\in n}`$ to $`0`$. Since each of $`PD=DB(FD)`$, $`DQ=(DF)BD`$, $`PDQ=DB(FD)FBD`$, $`P^2=DB(FD)BF`$, $`Q^2=FB(DF)BD`$, and $`P^2Q^2`$ contains $`FD`$ or $`DF`$ as a factor, entrywise reduction gives $`\pi_w(UaV)=\pi_w(D+F)`$. Taking determinants yields

```math
\pi_w\bigl(\det(UaV)\bigr)=\det\bigl(\pi_w(D+F)\bigr)=\prod_{i\in n}\pi_w(d_i+e_i)\ne 0
```

in the field $`\kappa_w`$. Therefore $`v_w(\det(UaV)_w)=1`$ for every finite place $`w`$, so the coordinatewise inverse $`(\det(UaV)_w^{-1})_w`$ lies in $`\widehat{\mathcal O}_E`$ and $`\det(UaV)`$ is a unit of $`\widehat{\mathcal O}_E`$. Because $`\det(UaV)=\det(U)\det(a)\det(V)`$ in the commutative ring $`\widehat{\mathcal O}_E`$, $`\det(a)`$ is a unit of $`\widehat{\mathcal O}_E`$, and hence $`a\in\mathrm{GL}_n(\widehat{\mathcal O}_E)`$.

We now verify the hypotheses of [a fixed orthonormal frame for an invertible Hermitian matrix](grh_exists_fixed_orthonormal_frame.md) for the ring $`\widehat{\mathcal O}_E`$ with its involution, the identity endomorphism $`\tau=\mathrm{id}_{\widehat{\mathcal O}_E}`$ of order $`1`$, and the matrix $`H=a^*a`$:

- **Profiniteness.** Under the restricted-product topology on $`A`$, the subring $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ carries the product topology. Each valuation ring $`\mathcal O_w`$ is compact and Hausdorff, so $`\widehat{\mathcal O}_E`$ is compact and Hausdorff by Tychonoff's theorem. Moreover, the ideals $`M\widehat{\mathcal O}_E`$ for nonzero $`M\in\mathbb N`$ form a neighborhood basis of $`0`$ in $`\widehat{\mathcal O}_E`$: for any nonzero $`M\in\mathbb N`$, $`M\mathcal O_w=\mathcal O_w`$ for all but finitely many $`w`$ and $`M\mathcal O_w`$ is open in $`\mathcal O_w`$ for every $`w`$, so $`M\widehat{\mathcal O}_E`$ is open; conversely, given a basic open neighborhood $`\prod_{w\in S}U_w\times\prod_{w\notin S}\mathcal O_w`$ of $`0`$ with $`S`$ finite, for each $`w\in S`$ the residue characteristic $`\ell_w`$ satisfies $`v_w(\ell_w)<1`$, so $`\ell_w^{m_w}\mathcal O_w\subseteq U_w`$ for some integer $`m_w\ge 1`$, and taking $`M=\prod_{w\in S}\ell_w^{m_w}\ge 1`$ gives $`M\widehat{\mathcal O}_E\subseteq\prod_{w\in S}U_w\times\prod_{w\notin S}\mathcal O_w`$. For any sequence $`(x_j)_{j\in\mathbb N}`$ in $`\widehat{\mathcal O}_E`$, the pushforward of the fixed hyperfilter (free ultrafilter) on $`\mathbb N`$ is an ultrafilter on the compact Hausdorff space $`\widehat{\mathcal O}_E`$ and thus converges to a unique limit $`L\in\widehat{\mathcal O}_E`$; by the neighborhood basis above, convergence to $`L`$ means precisely that $`M\mid x_j-L`$ in $`\widehat{\mathcal O}_E`$ eventually along the hyperfilter for every nonzero $`M\in\mathbb N`$. Hence $`\widehat{\mathcal O}_E`$ is [profinite](../definitions/grh_is_profinite_ring.md).
- **Tameness and skew unit.** The identity endomorphism $`\tau=\mathrm{id}_{\widehat{\mathcal O}_E}`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`1`$ at level $`0`$, since $`1>0`$, $`\tau^1=\mathrm{id}_{\widehat{\mathcal O}_E}`$, $`\tau(0)=0`$, the element $`1\in\widehat{\mathcal O}_E`$ satisfies $`\tau^0(1)-1=0`$, and the condition for $`0< i<1`$ is vacuous; it also commutes with the involution and fixes every element and matrix. Since $`E`$ is a CM number field containing a primitive $`5040`$th root of unity, [the existence of a unit of the form](grh_stably_unram_exists_is_unit_sub_star.md) $`y-\overline y`$ provides $`y\in\mathcal O_E`$ with $`y-\overline y\in\mathcal O_E^\times`$. Its image $`z\in\widehat{\mathcal O}_E`$ under the diagonal ring homomorphism $`\mathcal O_E\to\widehat{\mathcal O}_E`$ (which commutes with conjugation) is fixed by $`\tau`$ and satisfies that $`z-\overline z`$ is a unit of $`\widehat{\mathcal O}_E`$.
- **Matrix hypotheses.** Since $`a\in\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, its conjugate transpose $`a^*`$ is also invertible (with inverse $`(a^{-1})^*`$), so $`H=a^*a\in\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ is invertible, satisfies $`H^*=H`$, and is fixed by $`\tau`$.

Applying [a fixed orthonormal frame for an invertible Hermitian matrix](grh_exists_fixed_orthonormal_frame.md) to $`H=a^*a`$ gives $`T,W\in\mathrm{Mat}_{n\times n}(\widehat{\mathcal O}_E)`$ such that

```math
T=I_n+W(a^*a-I_n),\qquad T^*(a^*a)T=I_n.
```

Set $`u=aT\in\mathrm{Mat}_{n\times n}(\widehat{\mathcal O}_E)`$. Then $`u^*u=T^*a^*aT=I_n`$, so $`\det(u^*)\det(u)=1`$ in $`\widehat{\mathcal O}_E`$; hence $`\det(u)\in\widehat{\mathcal O}_E^\times`$ and $`u\in\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Moreover, $`(a^*a-I_n)X_0=a^*(aX_0)-X_0=a^*Y_0-X_0=0`$, so

```math
TX_0=\bigl(I_n+W(a^*a-I_n)\bigr)X_0=X_0,\qquad uX_0=a(TX_0)=aX_0=Y_0.
```

Let $`g\in\mathrm{GL}_n(A)`$ be the image of $`u\in\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ under entrywise application of $`\iota`$. Then $`g`$ lies in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ (viewed inside $`\mathrm{GL}_n(A)`$), and entrywise application of $`\iota`$ yields $`g^*I_ng=I_n`$ from $`u^*u=I_n`$ and $`gX=Y`$ from $`uX_0=Y_0`$; hence $`g\in K_f(E,n)`$ and $`gX=Y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L61-L63)

```lean
lemma witt_Ohat_of_orthonormal (h : Xᴴ * (1 : Matrix n n (𝔸f E)) * X = 1) (h' : Yᴴ * (1 :
  Matrix n n (𝔸f E)) * Y = 1) (hX : IsIntMatrix (Ô E) X) (hY : IsIntMatrix (Ô E) Y) : ∃ g ∈ Kf E n,
  g.1.1 * X = Y := by apply witt_Ô ⟨_, _, _, h⟩ ⟨_, _, _, h'⟩ <;> simp_all [star_mem_Ô, IsIntMatrix]
```
