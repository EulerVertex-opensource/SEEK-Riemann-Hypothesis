---
type: lemma
title: "Twisted diagonalization in a pro-Iwahori double coset"
status: draft
source:
  kind: note
depends_on: [grh_exists_iwasawa_bruhat]
uses_definitions: [lib_pro_p_iwahori_gln]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_twisted_conj_diag"
  module: "Lib.LocalGL.Iwahori.IwahoriConjugation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/IwahoriConjugation.lean"
  lines: "42-70"
  statement_hash: "851abcbaa36d"
  proof_hash: "03b63afbbd8b"
---

## Statement

Let $`F`$ be a field with a multiplicative valuation $`v\colon F\to\mathbb Z^{\mathrm{mult}}\cup\{0\}`$, where $`\mathbb Z^{\mathrm{mult}}`$ is the ordered multiplicative copy of $`\mathbb Z`$ and the adjoined zero is the least element. Let $`N\in\mathbb N`$, put $`J=\{0,\ldots,N-1\}`$, and fix $`g\in\mathrm{GL}_J(F)`$ and $`t\colon J\to F^\times`$ such that $`i\mapsto v(t_i)`$ is strictly increasing. Assume that the valuation ring $`\mathcal O_F=\{x\in F\mid v(x)\le 1\}`$ is compact in the valuation topology. Let $`\sigma\colon F\to F`$ be a unital ring endomorphism satisfying $`v(\sigma(x))=v(x)`$ for every $`x\in F`$. Assume that $`\sigma`$ is continuous and that its entrywise action $`\sigma_*\colon\mathrm{GL}_J(F)\to\mathrm{GL}_J(F)`$ is surjective.

Define $`I(1)`$ to be the subset of $`\mathrm{GL}_J(F)`$ consisting of all matrices $`a\in\mathrm{GL}_J(F)`$ satisfying
```math
v(a_{ij})\le 1\text{ for all }i,j\in J,\qquad v(a_{ij})<1\text{ for all }i,j\in J\text{ with }j< i,\qquad v(a_{ii}-1)<1\text{ for all }i\in J.
```
At $`N=0`$, the index set $`J`$ is empty, these conditions hold vacuously, and $`I(1)=\mathrm{GL}_J(F)`$ is the trivial group. In general, every $`a\in I(1)`$ has entries in $`\mathcal O_F`$ and reduces modulo $`\mathfrak p=\{x\in F\mid v(x)<1\}`$ to an upper unitriangular matrix, so $`\det(a)\in 1+\mathfrak p\subseteq\mathcal O_F^\times`$; thus $`I(1)`$ is the preimage in $`\mathrm{GL}_J(\mathcal O_F)`$ of the upper unitriangular subgroup over $`\mathcal O_F/\mathfrak p`$, hence a subgroup of $`\mathrm{GL}_J(F)`$. When $`N\ge 1`$ and $`v`$ is nontrivial—so $`v`$ is a discrete valuation (which holds automatically when $`N\ge 2`$ by strict increase of $`i\mapsto v(t_i)`$)—this subgroup coincides with the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md). If $`g`$ lies in the double coset $`I(1)\mathrm{diag}(t)I(1)`$ of the diagonal matrix $`\mathrm{diag}(t)`$, then there exist $`k\in I(1)`$ and $`d\colon J\to F^\times`$ such that $`\mathrm{diag}(d)\in I(1)`$ and
```math
k^{-1}g\sigma_*(k)=\mathrm{diag}(td),
```
where $`td`$ is the pointwise product.

## Proof

We first dispose of the cases $`N=0`$ and $`N=1`$. If $`N=0`$, then $`J=\emptyset`$ and $`\mathrm{GL}_J(F)=I(1)`$ consists solely of the unique empty matrix $`1`$; taking $`k=1\in I(1)`$ and the empty family $`d\colon\emptyset\to F^\times`$ gives $`\mathrm{diag}(d)=1\in I(1)`$ and $`k^{-1}g\sigma_*(k)=1=\mathrm{diag}(td)`$. If $`N=1`$, then $`J=\{0\}`$, every matrix in $`\mathrm{GL}_J(F)`$ is diagonal (identified with its $`(0,0)`$ entry in $`F^\times`$), and $`\mathrm{GL}_J(F)`$ is abelian. Write $`g=k_0\mathrm{diag}(t)r_0`$ with $`k_0,r_0\in I(1)`$. Take $`k=1\in I(1)`$ and define $`d\colon\{0\}\to F^\times`$ by $`d_0=t_0^{-1}g_{00}`$. Since $`\mathrm{GL}_{\{0\}}(F)`$ is abelian and $`I(1)`$ is a subgroup, we have $`\mathrm{diag}(d)=\mathrm{diag}(t)^{-1}g=\mathrm{diag}(t)^{-1}k_0\mathrm{diag}(t)r_0=k_0r_0\in I(1)`$. Because $`\sigma`$ is a unital ring endomorphism, $`\sigma_*(1)=1`$, and therefore $`k^{-1}g\sigma_*(k)=g=\mathrm{diag}(t)\mathrm{diag}(d)=\mathrm{diag}(td)`$.

Assume henceforth that $`N\ge 2`$. Since $`0<1`$ in $`J`$ and $`i\mapsto v(t_i)`$ is strictly increasing, we have $`0< v(t_0)< v(t_1)`$, hence $`0< v(t_0t_1^{-1})<1`$. Thus $`v`$ is nontrivial, so its value group $`v(F^\times)`$ is a nontrivial subgroup of $`\mathbb Z^{\mathrm{mult}}\cong\mathbb Z`$, meaning that $`v`$ is a discrete valuation. Since $`N\ge 2\ge 1`$ and $`v`$ is a discrete valuation, the entrywise subgroup $`I(1)`$ coincides with the pro-Iwahori subgroup linked in the statement.

Put $`T=\mathrm{diag}(t)`$ and $`\Phi=\sigma_*`$. For each $`m\in\mathbb Z`$ define the subgroup $`H_m=\{a\in\mathrm{GL}_J(F)\mid T^m aT^{-m}\in I(1)\}`$. For $`k\in I(1)`$ put $`X(k)=T^{-1}k^{-1}g\Phi(k)`$. Since $`\sigma`$ is a unital ring endomorphism, $`\Phi`$ is a group endomorphism of $`\mathrm{GL}_J(F)`$. By the entrywise definition of $`I(1)`$, for every $`a\in\mathrm{GL}_J(F)`$ and every $`m\in\mathbb Z`$,
```math
\Phi(a)\in H_m\quad\Longleftrightarrow\quad a\in H_m.
```
Indeed, the $`(i,j)`$ entry of $`T^m a T^{-m}`$ is $`(t_i/t_j)^m a_{ij}`$, while the $`(i,j)`$ entry of $`T^m\Phi(a)T^{-m}`$ is $`(t_i/t_j)^m\sigma(a_{ij})`$, which has the same valuation since $`v(\sigma(a_{ij}))=v(a_{ij})`$. The diagonal condition is unchanged as well because $`\sigma(a_{ii})-1=\sigma(a_{ii}-1)`$. Direct multiplication gives, for $`k,a\in I(1)`$,
```math
X(ka)=(T^{-1}a^{-1}T)X(k)\Phi(a).
```

We first show that for each $`q\in\mathbb N`$ there is a $`k\in I(1)`$ with $`X(k)\in H_m`$ for every integer $`0\le m\le q`$. Write $`g=k_0Tr_0`$ with $`k_0,r_0\in I(1)`$. By the membership equivalence above $`\Phi(k_0)\in H_0=I(1)`$, so $`X(k_0)=r_0\Phi(k_0)\in I(1)=H_0`$, giving the case $`q=0`$. Suppose $`k`$ works through $`q`$. Since $`J`$ is finite and linearly ordered of size $`N\ge 2`$, $`v`$ is a discrete valuation taking values in $`\mathbb Z^{\mathrm{mult}}\cup\{0\}`$, $`I(1)`$ coincides with the linked pro-Iwahori subgroup, and $`X(k)\in H_0=I(1)\subseteq\mathrm{GL}_J(F)`$, applying the [Iwasawa–Bruhat decomposition with a pro-Iwahori factor](grh_exists_iwasawa_bruhat.md) to $`X(k)`$ yields an upper unitriangular matrix $`u\in I(1)`$ such that $`L=u^{-1}X(k)`$ satisfies $`L_{ij}=0`$ for all $`i,j\in J`$ with $`i< j`$. Since $`u,X(k)\in I(1)`$ and $`I(1)`$ is a subgroup, we have $`L\in I(1)`$. Consider $`T^{-1}LT`$, whose $`(i,j)`$ entry is $`(t_j/t_i)L_{ij}`$: for $`i< j`$ this entry is $`0`$ (with valuation $`0\le 1`$); for $`i=j`$ it equals $`L_{ii}`$, so $`v(L_{ii})\le 1`$ and $`v(L_{ii}-1)<1`$; and for $`j< i`$, strict increase of $`i\mapsto v(t_i)`$ gives $`v(t_j/t_i)<1`$ while $`L\in I(1)`$ gives $`v(L_{ij})<1`$, so $`v((t_j/t_i)L_{ij})<1`$. By the entrywise definition of $`I(1)`$, $`T^{-1}LT\in I(1)`$, so $`u^{-1}X(k)\in H_{-1}`$. Moreover, for every integer $`r\ge 0`$, the $`(i,j)`$ entry of $`T^r u T^{-r}`$ is $`(t_i/t_j)^r u_{ij}`$: since $`u`$ is upper unitriangular and lies in $`I(1)`$, this entry is $`0`$ for $`j< i`$ (with valuation $`0<1`$), equals $`1`$ for $`i=j`$ (with $`v(1)\le 1`$ and $`v(1-1)=0<1`$), and for $`i< j`$ satisfies $`v((t_i/t_j)^r u_{ij})=v(t_i/t_j)^r v(u_{ij})\le 1`$ because $`v(t_i)< v(t_j)`$ and $`v(u_{ij})\le 1`$. Thus $`T^r u T^{-r}\in I(1)`$, so $`u\in H_r`$. Since each $`H_r`$ is a subgroup and $`X(k)\in H_r`$ for $`0\le r\le q`$, we have $`u^{-1}X(k)\in H_r`$ for every integer $`-1\le r\le q`$.

By surjectivity choose $`z\in\mathrm{GL}_J(F)`$ with $`\Phi(z)=u^{-1}X(k)`$. The membership equivalence gives $`z\in H_r`$ throughout $`-1\le r\le q`$, in particular $`z\in H_0=I(1)`$. Put $`k'=kz^{-1}`$. Using the multiplication identity for $`X`$ and $`X(k)=u\Phi(z)`$ gives
```math
X(k')=T^{-1}zT\,X(k)\Phi(z)^{-1}=T^{-1}zT\,u.
```
For each $`0\le m\le q+1`$, the condition $`z\in H_{m-1}`$ gives $`T^{-1}zT\in H_m`$, and $`u\in H_m`$ by the preceding argument. This proves the induction step.

We now show by induction on $`p\in\mathbb N`$ that for every $`q\in\mathbb N`$ some $`k\in I(1)`$ has $`X(k)\in H_m`$ for every integer $`-p\le m\le q`$. The preceding induction gives $`p=0`$. Given the assertion for $`p`$, fix $`q`$ and take $`k`$ that works on $`[-p,q+1]`$. Since $`1`$ belongs to this interval, $`a=TX(k)T^{-1}`$ lies in $`I(1)`$. The multiplication identity gives $`X(ka)=\Phi(a)`$ because $`T^{-1}a^{-1}T=X(k)^{-1}`$. For every integer $`-p-1\le m\le q`$, the condition $`X(k)\in H_{m+1}`$ gives $`a\in H_m`$, since $`T^m aT^{-m}=T^{m+1}X(k)T^{-(m+1)}`$. The membership equivalence gives $`X(ka)=\Phi(a)\in H_m`$, proving the assertion for $`p+1`$.

Equip $`M_J(F)=F^{J\times J}`$ with the product topology and $`\mathrm{GL}_J(F)`$ with the matrix-and-inverse topology induced by the embedding $`a\mapsto (a,a^{-1})\in M_J(F)\times M_J(F)`$. In the valuation topology on $`F`$, the maximal ideal $`\mathfrak p=\{x\in F\mid v(x)<1\}`$ is an open additive subgroup (since $`1\in\mathbb Z^{\mathrm{mult}}`$); its complement is a union of open cosets, so $`\mathfrak p`$ is clopen in $`F`$. Hence its translate $`1+\mathfrak p=\{x\in F\mid v(x-1)<1\}`$ is clopen in $`F`$, and the valuation ring $`\mathcal O_F=\{x\in F\mid v(x)\le 1\}`$—an additive subgroup containing $`\mathfrak p`$—is likewise clopen in $`F`$. Note that both $`\mathfrak p`$ and $`1+\mathfrak p`$ lie in $`\mathcal O_F`$. Let $`S=\prod_{(i,j)\in J\times J} S_{ij}\subseteq M_J(F)`$ be the finite product with $`S_{ij}=\mathcal O_F`$ for $`i< j`$, $`S_{ij}=1+\mathfrak p`$ for $`i=j`$, and $`S_{ij}=\mathfrak p`$ for $`j< i`$. Because each factor $`S_{ij}`$ is clopen in $`F`$ and contained in $`\mathcal O_F`$, the product $`S`$ is open and closed in $`M_J(F)`$, and in particular closed in the compact finite product $`\mathcal O_F^{J\times J}`$; hence $`S`$ is compact. By the entrywise definition of $`I(1)`$, a matrix $`a\in\mathrm{GL}_J(F)`$ lies in $`I(1)`$ if and only if $`a\in S`$, and as noted in the statement every $`a\in S`$ has entries in $`\mathcal O_F`$ and upper unitriangular reduction modulo $`\mathfrak p`$, so $`\det(a)\in 1+\mathfrak p\subseteq F^\times`$ and $`a`$ is invertible. Thus the continuous forgetful projection $`\mathrm{GL}_J(F)\to M_J(F)`$ maps $`I(1)`$ bijectively onto $`S`$, and $`I(1)`$ is the preimage of the clopen set $`S`$, hence open and closed in $`\mathrm{GL}_J(F)`$. Moreover, on $`S`$ the inverse $`a^{-1}=(\det a)^{-1}\mathrm{adj}(a)`$ depends continuously on $`a`$: the determinant and adjugate are polynomials in the entries, and inversion on $`F^\times`$ is continuous in the valuation topology (for $`y\in F^\times`$ and $`v(x-y)< v(y)`$, the ultrametric inequality gives $`v(x)=v(y)`$ and hence $`v(x^{-1}-y^{-1})=v(y)^{-2}v(x-y)`$). Therefore $`a\mapsto (a,a^{-1})`$ is continuous on $`S`$, so the inverse bijection $`S\to I(1)`$ is continuous and $`I(1)`$ is compact as the continuous image of $`S`$. Each $`H_m`$ is closed in $`\mathrm{GL}_J(F)`$ as the preimage of the closed set $`I(1)`$ under the continuous conjugation map $`a\mapsto T^m a T^{-m}`$. The entrywise action $`\Phi`$ is continuous because $`\sigma`$ is continuous: in the matrix-and-inverse coordinates for $`\mathrm{GL}_J(F)`$, it applies $`\sigma`$ entrywise to both $`a`$ and $`a^{-1}`$. It follows from continuity of multiplication and inversion in $`\mathrm{GL}_J(F)`$ that $`X\colon I(1)\to\mathrm{GL}_J(F)`$ is continuous. For each $`s\in\mathbb N`$ the set
```math
E_s=\{k\in I(1)\mid X(k)\in H_m\text{ for every integer }-s\le m\le s\}
```
is therefore a finite intersection of closed sets, hence closed in $`I(1)`$. These sets are nested ($`E_{s+1}\subseteq E_s`$) and nonempty by the interval assertion. Compactness of $`I(1)`$ gives a $`k\in\bigcap_{s\in\mathbb N} E_s`$, so $`X(k)\in H_m`$ for every $`m\in\mathbb Z`$.

Fix distinct $`i,j\in J`$ and suppose $`X(k)_{ij}\ne 0`$. Let $`\ell\colon\mathbb Z^{\mathrm{mult}}\xrightarrow{\sim}\mathbb Z`$ be the order-preserving group isomorphism. The entry bound in the definition of $`I(1)`$, applied to the $`(i,j)`$ entry $`(t_i/t_j)^m X(k)_{ij}`$ of $`T^m X(k)T^{-m}\in I(1)`$, gives
```math
\ell(v(X(k)_{ij}))+m\bigl(\ell(v(t_i))-\ell(v(t_j))\bigr)\le 0
\qquad\text{for every }m\in\mathbb Z.
```
The coefficient of $`m`$ is nonzero by strict increase. Taking $`m`$ with the same sign as that coefficient and with sufficiently large absolute value makes the left-hand side positive, a contradiction. Thus $`X(k)`$ is diagonal. Since $`X(k)\in H_0=I(1)`$, we have $`v(X(k)_{ii}-1)<1=v(1)`$ for every $`i\in J`$, so the ultrametric inequality gives $`v(X(k)_{ii})=v(1+(X(k)_{ii}-1))=1`$ and hence $`X(k)_{ii}\in F^\times`$; thus the diagonal entries of $`X(k)`$ define a family $`d\colon J\to F^\times`$. Then $`X(k)=\mathrm{diag}(d)\in I(1)`$. Multiplying the defining identity for $`X(k)`$ on the left by $`T`$ gives $`k^{-1}g\sigma_*(k)=T\mathrm{diag}(d)=\mathrm{diag}(td)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/IwahoriConjugation.lean#L42-L70)

```lean
/-- Let σ be a continuous isometric endomorphism of the local field F, surjective on GL_n(F),
and t diagonal with strictly increasing absolute values. Every g in I₁tI₁ (I₁ the pro-p
Iwahori subgroup) satisfies k⁻¹gσ(k) = td with k, d in I₁, d diagonal. -/
lemma exists_twisted_conj_diag [CompactSpace 𝒪[F]]
    (σ : F →+* F) (hσ : ∀ x, v (σ x) = v x) (cont : Continuous σ) (sur :
  (⇑(map (n := Fin N) σ)).Surjective) (hg : g ∈ iwahoriDoubleCoset t) : ∃ k ∈ proIwahori, ∃ d,
  diagGL d ∈ proIwahori ∧ k⁻¹ * g * k.map σ = diagGL (t * d) := by
  let H (j : ℤ) := (MulAut.conj (diagGL t) ^ j).comapSubgroup proIwahori
  let X (k : proIwahori) := (diagGL t)⁻¹ * (k.1⁻¹ * g * .map σ k)
  have L {j g} : g.map σ ∈ H j ↔ g ∈ H j := by
    simp [H, ← map_inv, ← hσ (g _ _ - 1), mul_left_comm (_ ^ j), *]
  choose f h using (Nat.rec (Nat.rec (let ⟨k, p, _, q, e⟩ := mem_doubleCoset.1 hg
    ⟨⟨k, p⟩, by simp [X, (H 0).mul_mem q (L.2 p), *]⟩) fun y ⟨k, hc⟩ ↦
    (exists_unipotent_conj_mem_proIwahori ht.monotone (hc 0)).rec fun u ⟨hu,
    _⟩ ↦ let ⟨z, hp⟩ := sur (u⁻¹ * X k)
    have U (j : ℕ) : u ∈ H j := by simpa [H, ← map_pow] using
      conj_unitriangular_mem_proIwahori (pow_mem ht.monotone j) hu
    have B (j : ℕ) (h : j ≤ y.succ := by grind) : z ∈ H (j + -1) :=
      by cases j; rwa [← L, hp]; grind [mul_mem, inv_mem]
    ⟨k * ⟨_, B 1⟩⁻¹, fun j a ↦ by lift j to ℕ using a.1; simpa [X, H, *] using
      (proIwahori.mul_mem (B j) (U j))⟩) fun _ h y ↦ let ⟨k, hc⟩ := h y.succ
    ⟨k * ⟨_, hc 1⟩, fun j a ↦ by simpa [X] using (@L _ (⟨_, hc 1⟩ : proIwahori)).2 (by simpa [H]
      using (hc (j + 1)))⟩ : ∀ x y : ℕ, ∃ k, ∀ j (_ : j ∈ Set.Icc (-↑x) ↑y := by grind), X k ∈ H j)
  have ⟨k, K⟩ := exists_clusterPt_of_compactSpace (atTop.map (diag f))
  have K j : k ∈ X ⁻¹' H j := ((proIwahori.isClosed_of_isOpen isOpen_proIwahori).preimage
    (by simp; fun_prop)).mem_of_mapClusterPt K (.mono (mem_atTop j.natAbs) fun _ _ ↦ h ..)
  use k, k.2, (.mk0 _ <| v.pos_iff.1 <| v_diag_eq_one_of_mem_proIwahori (K 0) · ▸ one_pos),
    diagGL_mem_proIwahori.2 (K 0).2.2,
    map_mul diagGL t _ ▸ eq_mul_of_inv_mul_eq (Units.ext (IsDiag.diagonal_diag fun i j h ↦ by_contra
    fun e : X k i j ≠ 0 ↦ have A m := (by simpa [← map_inv, ← log_le_log, e] using
      (mem_proIwahori.1 (K (m - m * (v (X k i j)).log))).1 i j)
    by cases h.lt_or_gt <;> nlinarith [A 1, A (-1), by simpa [← log_lt_log] using ht ‹_›]).symm)
```
