---
type: lemma
title: "Mahler’s compactness criterion for the adelic unitary group"
status: draft
source:
  kind: note
depends_on: [lib_adelic_mahler_criterion, grh_exists_short_basis_matrix]
uses_definitions: [grh_space_height, grh_space_gamma, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Space.mahler_criterion"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "147-152"
  statement_hash: "fc41ccc08b0a"
  proof_hash: "28be29962119"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, possibly empty, and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. Use the chosen embeddings in the diagonal map $`E\to\mathbb A_E`$, and write $`A_{\mathbb A}`$ for its entrywise application to a matrix $`A`$ over $`E`$.

Let $`V=(J,x)`$ consist of $`J\in M_n(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Here $`*`$ denotes transpose followed by the relevant involution. Let $`G`$ be the product of the complex unitary groups of $`\mathrm{diag}(s)`$ over the infinite places and the unitary group of the identity over $`\mathbb A_{E,f}`$, with its adelic topology. Identify its elements with adelic matrices and put
```math
\Gamma_V=\{x^{-1}u_{\mathbb A}x:u\in\mathrm{GL}_n(E),\ u^*Ju=J\}\subseteq G.
```
For $`g\in G`$ and $`y\in E^n`$, put $`z_g(y)=(xg)^{-1}y_{\mathbb A}`$, with $`y_{\mathbb A}`$ the diagonal image of $`y`$. Let $`L_g`$ consist of those $`y`$ for which every coordinate of the finite adelic part of $`z_g(y)`$ is integral at every finite place. Write $`z_g(y)_\infty`$ for the complex coordinate vector indexed by the infinite places and $`n`$. Define
```math
\mathrm{ht}_V(g)=\left(\inf\bigl(\{1\}\cup\{\|z_g(y)_\infty\|_2:y\in L_g,\ y\ne0\}\bigr)\right)^{-1},
```
using the real inverse convention $`0^{-1}=0`$. For every $`R\in\mathbb R`$ there exists a compact set $`C\subseteq G`$ such that every $`g\in G`$ with $`\mathrm{ht}_V(g)\le R`$ admits a $`\gamma\in\Gamma_V`$ with $`\gamma g\in C`$.

## Proof

The [adelic Mahler criterion](../library/godement_domaines_fondamentaux/assets/lib_adelic_mahler_criterion.md) concerns $`\mathrm{GL}_n`$; the passage to the unitary group goes through a short basis and the finiteness of rational points in compact sets, as follows. If $`n`$ is empty, $`G`$ is a point and there is nothing to prove, so assume $`n`$ nonempty.

**Claim (bounded frames).** For every compact $`C\subseteq M_n(\mathbb A_E)`$ there is a compact $`K\subseteq G`$ such that, whenever $`g\in G`$ and $`r\in\mathrm{GL}_n(E)`$ satisfy $`xg^{-1}x^{-1}r_{\mathbb A}\in C`$, some $`\gamma\in\mathrm{GL}_n(E)`$ with $`\gamma^*J\gamma=J`$ has $`x^{-1}\gamma_{\mathbb A}x\,g\in K`$.

*Proof.* Since $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ is a Hausdorff topological commutative ring with continuous involution $`*`$ (complex conjugation at each infinite place and the continuous involution induced by complex conjugation on $`E`$ on $`\mathbb A_{E,f}`$), matrix multiplication and conjugate transpose are continuous on the Hausdorff space $`M_n(\mathbb A_E)`$. In particular, the map $`q(c)=c^*J_{\mathbb A}c`$ is continuous, so $`q(C)`$ is compact. Since $`E`$ embeds injectively as a discrete (hence closed, as $`\mathbb A_E`$ is Hausdorff) additive subgroup of $`\mathbb A_E`$, the matrices $`M_n(E)`$ embed injectively as a closed discrete subgroup of $`M_n(\mathbb A_E)`$; its intersection with the compact set $`q(C)`$ is closed, discrete, and compact, hence finite, so the set $`\mathcal T`$ of $`T\in M_n(E)`$ with $`T_{\mathbb A}\in q(C)`$ is finite. For each $`T\in\mathcal T`$ of the form $`r^*Jr`$ with $`r\in\mathrm{GL}_n(E)`$, fix one such $`r_T`$. Let $`D`$ be the union, over these finitely many $`T`$, of the sets $`x^{-1}C(r_T)_{\mathbb A}^{-1}x`$; each is compact as the continuous image of $`C`$ under left multiplication by $`x^{-1}`$ and right multiplication by $`(r_T)_{\mathbb A}^{-1}x`$, so $`D`$ is compact in $`M_n(\mathbb A_E)`$.

Put $`H=J_{s,\mathbb A}\in M_n(\mathbb A_E)`$, which is invertible (indeed $`H^2=I_n`$, so $`H^{-1}=H`$). Under the entrywise homeomorphism $`M_n(\mathbb A_E)\cong(\prod_{w\mid\infty}M_n(\mathbb C))\times M_n(\mathbb A_{E,f})`$, the group $`G`$ identifies algebraically with $`U(H)=\{h\in\mathrm{GL}_n(\mathbb A_E):h^*Hh=H\}`$. For any matrix $`h\in M_n(\mathbb A_E)`$ satisfying $`h^*Hh=H`$, the matrix $`k=H^{-1}h^*H`$ satisfies $`kh=I_n`$; taking determinants over the commutative ring $`\mathbb A_E`$ yields $`\det(k)\det(h)=1`$, so $`\det(h)\in\mathbb A_E^\times`$, whence $`h\in\mathrm{GL}_n(\mathbb A_E)`$ (by the adjugate formula) with two-sided inverse $`h^{-1}=k=H^{-1}h^*H`$. Thus the image of $`G`$ in $`M_n(\mathbb A_E)`$ is the solution set $`\{h\in M_n(\mathbb A_E):h^*Hh=H\}`$, which is closed in $`M_n(\mathbb A_E)`$, and on $`G`$ inversion is given by $`h^{-1}=H^{-1}h^*H`$, a continuous function of the matrix entries. Furthermore, each factor of $`G`$ carries the subspace topology from $`\mathrm{GL}_n(\mathbb C)`$ or $`\mathrm{GL}_n(\mathbb A_{E,f})`$, whose topology is induced by $`m\mapsto(m,m^{-1})`$, so taking the product and reordering coordinates via $`M_n(\mathbb A_E)\cong(\prod_{w\mid\infty}M_n(\mathbb C))\times M_n(\mathbb A_{E,f})`$ shows that the adelic group topology on $`G`$ is induced by $`h\mapsto(h,h^{-1})\in M_n(\mathbb A_E)\times M_n(\mathbb A_E)`$. On $`G`$, this map factors as the matrix inclusion $`G\hookrightarrow M_n(\mathbb A_E)`$ followed by the graph map $`m\mapsto(m,H^{-1}m^*H)`$ from $`M_n(\mathbb A_E)`$ to $`M_n(\mathbb A_E)\times M_n(\mathbb A_E)`$. Because $`m\mapsto H^{-1}m^*H`$ is continuous, the graph map is a topological embedding (its continuous left inverse is the first projection), so the topology on $`G`$ induced by $`h\mapsto(h,h^{-1})`$ coincides with the subspace topology inherited from $`M_n(\mathbb A_E)`$. Consequently $`G\hookrightarrow M_n(\mathbb A_E)`$ is a closed embedding. Hence $`D\cap G`$ is a closed subset of the compact set $`D`$, so $`D\cap G`$ is compact in the matrix subspace topology and therefore in the adelic group topology on $`G`$. Since inversion $`h\mapsto h^{-1}`$ is continuous on $`G`$, the set $`K=\{h\in G:h^{-1}\in D\}=(D\cap G)^{-1}`$ is compact in $`G`$.

Now let $`c=xg^{-1}x^{-1}r_{\mathbb A}\in C`$. Since $`g\in G`$ preserves $`H=x^*J_{\mathbb A}x`$, so does $`g^{-1}`$, whence $`u=xg^{-1}x^{-1}`$ satisfies $`u^*J_{\mathbb A}u=(x^{-1})^*(g^{-1})^*Hg^{-1}x^{-1}=(x^{-1})^*Hx^{-1}=J_{\mathbb A}`$. Because the diagonal map $`E\to\mathbb A_E`$ commutes with the involutions, $`(r_{\mathbb A})^*=(r^*)_{\mathbb A}`$, and hence $`q(c)=r_{\mathbb A}^*u^*J_{\mathbb A}ur_{\mathbb A}=r_{\mathbb A}^*J_{\mathbb A}r_{\mathbb A}=(r^*Jr)_{\mathbb A}`$. Thus $`T=r^*Jr\in\mathcal T`$, and $`r_T`$ is defined with $`r_T^*Jr_T=T`$. Put $`\gamma=r_Tr^{-1}\in\mathrm{GL}_n(E)`$. Then $`\gamma^*J\gamma=(r^{-1})^*(r_T^*Jr_T)r^{-1}=(r^{-1})^*(r^*Jr)r^{-1}=J`$. It follows that $`\gamma_{\mathbb A}^*J_{\mathbb A}\gamma_{\mathbb A}=J_{\mathbb A}`$, so $`x^{-1}\gamma_{\mathbb A}x\in\Gamma_V\subseteq G`$ and therefore $`x^{-1}\gamma_{\mathbb A}x\,g\in G`$. Moreover,
```math
(x^{-1}\gamma_{\mathbb A}x\,g)^{-1}=g^{-1}x^{-1}r_{\mathbb A}(r_T)_{\mathbb A}^{-1}x=x^{-1}c\,(r_T)_{\mathbb A}^{-1}x\in D,
```
so $`x^{-1}\gamma_{\mathbb A}x\,g\in K`$.

**Proof of the statement.** By [the short basis lemma](grh_exists_short_basis_matrix.md) there is $`c_0\in\mathbb N`$ such that every $`g\in G`$ admits $`Y\in\mathrm{GL}_n(E)`$ whose columns $`Y_j`$ lie in $`L_g`$ and satisfy $`\|z_g(Y_j)_\infty\|_2\le c_0\mathrm{ht}_V(g)`$; here $`L_g`$ and $`z_g(\cdot)_\infty`$ are the base lattice and archimedean coordinates of the translate $`V\cdot g=(J,xg)`$, as in the statement. Let
```math
C_0=\{m\in M_n(\mathbb A_E):|m_{w,ij}|\le c_0\max(R,0)\text{ at every infinite place }w,\ m_f\in M_n(\widehat{\mathcal O}_E)\}.
```
This set is compact as a finite product over $`n\times n`$ of compact closed discs in $`\mathbb C`$ (one for each infinite place) and the compact subring $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$; since left multiplication by $`x`$ is continuous on $`M_n(\mathbb A_E)`$, the set $`C=x\,C_0`$ is also compact. Let $`K`$ be the compact set given by the Claim for $`C`$. If $`\mathrm{ht}_V(g)\le R`$, take $`Y`$ as above. The $`j`$-th column of $`(xg)^{-1}Y_{\mathbb A}`$ is $`z_g(Y_j)`$, whose finite part lies in $`\widehat{\mathcal O}_E^{\,n}`$ and whose archimedean entries have absolute value at most $`\|z_g(Y_j)_\infty\|_2\le c_0\mathrm{ht}_V(g)\le c_0R\le c_0\max(R,0)`$ (since $`c_0\ge 0`$). So $`(xg)^{-1}Y_{\mathbb A}\in C_0`$, that is,
```math
xg^{-1}x^{-1}Y_{\mathbb A}=x\,(xg)^{-1}Y_{\mathbb A}\in C.
```
The Claim with $`r=Y`$ gives $`\gamma\in\mathrm{GL}_n(E)`$ with $`\gamma^*J\gamma=J`$ and $`x^{-1}\gamma_{\mathbb A}x\,g\in K`$. Since $`x^{-1}\gamma_{\mathbb A}x\in\Gamma_V`$, this proves the statement with the compact set $`K`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L147-L152)

```lean
/-- Mahler's criterion: for every real R there is a compact C ⊂ G such that each g in G of
height ht(g) ≤ R has a translate γg in C with γ ∈ Γ.

Known result: Reduction theory: Mahler-Godement compactness, finite covolume, adelic Minkowski
theorems. -/
lemma Space.mahler_criterion R : ∃ C, IsCompact C ∧ ∀ g, V.height g ≤ R → ∃ γ ∈ V.Γ, γ * g ∈
    C := (V.exists_isCompact_of_bounded_frame
  ((isCompact_closedBall_prod_integral _).matrix.smul V.x) ⊤).imp fun _ ↦ .imp_right fun k g a ↦
  (V.exists_short_basis_matrix.choose_spec g).rec fun Y h ↦ (k g ⟨Y, ⟨⟩⟩ ⟨_, fun i j ↦ ⟨by
  simpa [pi_norm_le_iff_of_nonempty] using! fun w ↦ (norm_apply_le _ (w, i)).trans (by grw [(h j).2,
    a]), (h j).1 i⟩, .symm (congr($(mul_assoc ..) * _).trans (mul_assoc ..))⟩).rec (by tauto)
```
