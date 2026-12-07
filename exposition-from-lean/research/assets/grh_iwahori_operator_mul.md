---
type: lemma
title: "Multiplicativity of dominant pro-$`p`$ Iwahori operators"
status: draft
source:
  kind: note
depends_on: [lib_iwahori_factorization_hecke_multiplicative]
uses_definitions: [lib_pro_p_iwahori_gln, grh_compact_mean]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "iwahori_operator_mul"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "333-338"
  statement_hash: "446b0ae02467"
  proof_hash: "ec0cc82960ef"
---

## Statement

Let $`n`$ be a finite linearly ordered index set and let $`F`$ be a field with a valuation $`v`$ taking values in $`\mathbb Z`$ written multiplicatively with an adjoined zero. Assume that the valuation ring $`\mathcal O_F=\{a\in F:v(a)\le 1\}`$ is compact in the valuation topology. Let $`G=\mathrm{GL}_n(F)`$ with its induced topology and let $`\rho`$ be a smooth complex representation of $`G`$ on $`V`$, so that every vector is fixed by all elements in some neighborhood of the identity.

Let $`I(1)`$ be the subgroup of $`G`$ consisting of the matrices $`g\in G`$ such that
```math
v(g_{ij})\le 1 \quad (i,j\in n), \qquad v(g_{ij})<1 \quad (j< i), \qquad v(g_{ii}-1)<1 \quad (i\in n).
```
When $`v`$ is nontrivial (hence a discrete valuation) and $`n`$ is nonempty (identified via its linear order with $`\{1,\dots,|n|\}`$), $`I(1)`$ is the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) of $`G`$. Write $`M=e_{I(1)}`$ for the [compact averaging operator](../definitions/grh_compact_mean.md) of $`\rho`$ over $`I(1)`$. For $`s\colon n\to F^\times`$, let $`\mathrm{diag}(s)`$ be the diagonal matrix with entries $`s_i`$ and set $`U_s=M\circ\rho(\mathrm{diag}(s))`$.

For every $`t,t'\colon n\to F^\times`$ and every $`x\in V`$, assume that $`v(t_i)\le v(t_j)`$ and $`v(t'_i)\le v(t'_j)`$ whenever $`i\le j`$ (that is, $`t,t'\in T^{+}`$), and that $`\rho(k)x=x`$ for every $`k\in I(1)`$. Then
```math
U_t(U_{t'}x)=U_{tt'}x,
```
where $`tt'`$ denotes pointwise multiplication.

## Proof

Put $`K=I(1)`$ and, for $`s\colon n\to F^\times`$, $`a_s=\mathrm{diag}(s)`$. The averaging operator $`e_K`$ is the average of $`\rho(k)`$ over $`K`$ for the normalized Haar measure on the compact open group $`K`$: the average of $`\rho(a^{-1}b)x`$ over $`(a,b)\in K\times K`$ is the same, since $`a^{-1}b`$ is equidistributed in $`K`$. In particular $`e_K`$ is the identity on $`V^K`$, the image of $`e_K`$ is $`V^K`$, and $`e_K\rho(k)=e_K`$ for $`k\in K`$.

**The trivial valuation.** If $`v`$ is trivial, then $`F=\mathcal O_F`$ is compact and discrete, hence finite, and $`K`$ is the group of upper unitriangular matrices. Diagonal matrices normalize $`K`$, so $`e_K\rho(a_s)=\rho(a_s)e_K`$. Then $`U_tU_{t'}x=e_K\rho(a_t)\rho(a_{t'})e_Kx=e_K\rho(a_{tt'})x`$, since $`e_Kx=x`$.

**The general case.** If $`v`$ is nontrivial, it is a discrete valuation, and with compact $`\mathcal O_F`$ the field $`F`$ is a nonarchimedean local field. Apply [the multiplicativity of Hecke operators at contracting elements](../library/casselman_admissible_representations/assets/lib_iwahori_factorization_hecke_multiplicative.md) to $`G=\mathrm{GL}_n(F)`$, the upper triangular Borel subgroup $`P=TN`$, the opposite unipotent radical $`N^-`$, and the compact open subgroup $`K`$. The group $`K`$ has an Iwahori factorization: an element of $`K`$ has leading principal minors in $`1+\mathfrak p`$, so its Gauss decomposition $`k=n^-\,d\,n`$ has $`n^-\in K\cap N^-`$, $`d\in K\cap T`$ and $`n\in K\cap N`$, and this decomposition is unique. If $`t`$ satisfies $`v(t_i)\le v(t_j)`$ for $`i\le j`$, then conjugation by $`a_t`$ multiplies the entry $`(i,j)`$ of an element of $`N`$ by $`t_i/t_j`$, which has valuation at most $`1`$ for $`i< j`$. Likewise, conjugation by $`a_t^{-1}`$ multiplies the entry $`(i,j)`$ of an element of $`N^-`$ by $`t_j/t_i`$, which has valuation at most $`1`$ for $`i>j`$. Hence $`a_t\in A^-`$, and the same holds for $`t'`$. This matches the project's ordering convention for dominance with the cited contraction condition.

Fix $`a,b\in A^-`$. It remains to relate the normalized operators $`U_s`$ to the Hecke operators $`\pi(\mathbf 1_{KaK})`$ on $`V^K`$ induced by $`\rho`$, with the left Haar measure on $`G`$ normalized by $`\mathrm{vol}(K)=1`$. Because $`K`$ is compact and open, the double coset $`KaK`$ (the continuous image of $`K\times K`$ under $`(k,k')\mapsto kak'`$) is compact and is partitioned by pairwise disjoint open left cosets $`gK`$, so it is a finite nonempty union $`KaK=\bigsqcup_{i=1}^m g_iK`$ (containing $`aK`$). By left invariance of the Haar measure, each coset $`g_iK`$ has volume $`\mathrm{vol}(g_iK)=\mathrm{vol}(K)=1`$, hence $`\mathrm{vol}(KaK)=m\ge 1`$. For $`y\in V^K`$, the integrand $`g\mapsto \rho(g)y`$ is constant on each coset $`g_iK`$, so $`\pi(\mathbf 1_{KaK})y=\int_{KaK}\rho(g)y\,dg=\sum_{i=1}^m\rho(g_i)y`$. On the other hand, left multiplication by $`K`$ acts transitively on the $`m`$ cosets $`g_iK`$ via $`k\mapsto kaK`$, with open stabilizer $`K_a=K\cap aKa^{-1}`$ at $`aK`$; the fibers of $`k\mapsto kaK`$ are the $`m`$ left cosets of $`K_a`$ in $`K`$, which all have normalized Haar measure $`1/m`$ by left invariance, so $`k\mapsto kaK`$ pushes the normalized Haar probability measure on $`K`$ forward to the uniform distribution on $`\{g_1K,\dots,g_mK\}`$. Since $`k\mapsto\rho(k)\rho(a)y=\rho(ka)y`$ depends only on the coset $`kaK`$, averaging over $`K`$ yields $`e_K\rho(a)y=\frac{1}{m}\sum_{i=1}^m\rho(g_i)y`$, and therefore $`\pi(\mathbf 1_{KaK})y=\mathrm{vol}(KaK)\,e_K\rho(a)y`$. Integrating the identity $`\mathbf 1_{KaK}*\mathbf 1_{KbK}=\mathbf 1_{KabK}`$ over $`G`$ gives $`\mathrm{vol}(KaK)\mathrm{vol}(KbK)=\mathrm{vol}(KabK)`$ by Fubini's theorem and left invariance of the Haar measure. Now $`x\in V^K`$ and $`U_{t'}x\in V^K`$, so
```math
U_t(U_{t'}x)=\frac{\pi(\mathbf 1_{Ka_tK})\pi(\mathbf 1_{Ka_{t'}K})x}{\mathrm{vol}(Ka_tK)\mathrm{vol}(Ka_{t'}K)}=\frac{\pi(\mathbf 1_{Ka_{tt'}K})x}{\mathrm{vol}(Ka_{tt'}K)}=U_{tt'}x,
```
using $`a_ta_{t'}=a_{tt'}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L333-L338)

```lean
/-- For a smooth representation of GL_n(F), dominant t, t' and x fixed by the pro-p Iwahori
subgroup I₁, the operators U_t = (mean over I₁)∘ρ(diag t) satisfy U_t U_{t'} x = U_{tt'} x. -/
@[local simp] lemma iwahori_operator_mul {ρ : Rep ℂ (GL n F)} [IsSmoothRep ρ.ρ] {t t' : n → _} {x}
    (ht : t ∈ dominantTorus) (ht' : t' ∈ dominantTorus) (hx : x ∈ levelSpace ρ.ρ proIwahori) :
  compactMean ρ.ρ proIwahori (ρ (diagGL t) (compactMean ρ.ρ proIwahori (ρ (diagGL t') x))) =
  compactMean ρ.ρ proIwahori (ρ (diagGL (t * t')) x) := by rw [map_compactMean_of_factor _ fun _ k ↦
  (exists_unipotent_conj_mem_proIwahori ht' k).imp fun _ ↦
  .imp (conj_unitriangular_mem_proIwahori ht) (by simpa using hx ⟨_, ·⟩)] <;> simp_all
```
