---
type: lemma
title: "Exponent identity for monomial translates of a parahoric-fixed vector"
status: draft
source:
  kind: note
depends_on: [grh_exists_iwasawa_bruhat]
uses_definitions: [lib_standard_parahoric_gln, grh_is_exponent, grh_compact_mean]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsExponent.apply_monomial_translate"
  module: "Lib.LocalGL.Iwahori.IwahoriInjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/IwahoriInjective.lean"
  lines: "117-129"
---

## Statement

Let $`F`$ be a field with a valuation $`v`$ valued in the multiplicative copy of $`\mathbb Z`$ with zero adjoined (writing $`\exp(k)`$ for the value corresponding to $`k\in\mathbb Z`$), with compact valuation ring $`\mathcal O_F`$, and let $`\varpi\in F^\times`$ with $`v(\varpi)=\exp(-1)`$. Let $`N\in\mathbb N`$, write $`I=\{0,\ldots,N-1\}`$, and let $`\rho`$ be a smooth complex representation of $`\mathrm{GL}_N(F)`$ on $`V`$. Let $`\xi\colon(F^\times)^I\to\mathbb C^\times`$ be a homomorphism and let $`\ell\colon V\to\mathbb C`$ be an [exponent](../definitions/grh_is_exponent.md) for $`\xi`$. Let $`K\le\mathrm{GL}_N(F)`$ be a subgroup, let $`y\in V^K`$ lie in the level space of $`K`$, and let $`c\colon\mathbb N\to\mathbb N`$. Define $`\mathcal P_c=\{g\in\mathrm{GL}_N(\mathcal O_F)\mid v(g_{ij})<1\text{ whenever }i,j\in I\text{ and }c(j)< c(i)\}`$ (for $`N\ge 1`$, identifying $`I`$ with $`\{1,\ldots,N\}`$, this is the [block parahoric](../library/iwahori_bruhat_decomposition/definitions/lib_standard_parahoric_gln.md) associated with the restriction of $`c`$ to $`I`$; for $`N=0`$, $`I`$ is empty, the entry condition is vacuous, and $`\mathcal P_c=\mathrm{GL}_0(F)=\{1\}`$). Assume that every $`g\in\mathcal P_c`$ with $`v(g_{ii}-1)<1`$ for all $`i\in I`$ lies in $`K`$. Let $`\sigma`$ be a permutation of $`I`$ and $`t\in(F^\times)^I`$, and assume that for all $`a,b\in I`$ with $`\sigma(b)<\sigma(a)`$,

```math
v(t_{\sigma(b)})\le v(t_{\sigma(a)})\qquad\text{or}\qquad\Bigl(c(a)\le c(b)\ \text{and}\ v(t_{\sigma(b)})\le v(t_{\sigma(a)})\,v(\varpi)^{-1}\Bigr).
```

Then, with $`\mathrm{diag}(t)`$ the diagonal matrix and $`P_\sigma`$ the permutation matrix satisfying $`P_\sigma e_j=e_{\sigma(j)}`$ (so $`(P_\sigma)_{ij}=\delta_{i,\sigma(j)}`$),

```math
\ell\bigl(\rho(\mathrm{diag}(t)P_\sigma)\,y\bigr)=\xi(t)\,\ell\bigl(\rho(P_\sigma)\,y\bigr).
```

## Proof

If $`N=0`$, then $`I`$ is empty, the entry condition defining $`\mathcal P_c`$ is vacuous, the group $`\mathrm{GL}_0(F)`$ and torus $`(F^\times)^I`$ are trivial, so $`\mathrm{diag}(t)=P_\sigma=1`$ and $`\xi(t)=1`$, and the desired identity reduces to $`\ell(y)=\ell(y)`$. Assume henceforth that $`N\ge 1`$. Write $`\exp(m)`$ for the element of the multiplicative value group corresponding to $`m\in\mathbb Z`$.

Write $`D_s=\mathrm{diag}(s)`$ and let $`e=e_{I(1)}`$ be the [mean operator](../definitions/grh_compact_mean.md) over $`I(1)`$, which is compact as an open (hence closed) subgroup of the compact group $`\mathrm{GL}_N(\mathcal O_F)`$. Explicitly, setting $`D=I(1)\times I(1)`$, $`f_z(a,b)=\rho(a^{-1}b)z`$, and $`S_z=\{s\in D\mid f_z(ds)=f_z(d)\text{ for all }d\in D\}`$, we have

```math
ez=[D:S_z]^{-1}\cdot\sum_{dS_z\in D/S_z}f_z(d),
```

where $`[D:S_z]`$ is a finite positive integer by smoothness of $`\rho`$ and compactness of $`I(1)`$. For any $`k\in I(1)`$, put $`h=(1,k)\in D`$. Then $`f_{\rho(k)z}(a,b)=\rho(a^{-1}b)\rho(k)z=\rho(a^{-1}bk)z=f_z(a,bk)`$, so $`f_{\rho(k)z}(d)=f_z(dh)`$ for all $`d\in D`$. Hence $`s\in D`$ lies in $`S_{\rho(k)z}`$ if and only if $`f_z(dsh)=f_z(dh)`$ for all $`d\in D`$; substituting $`d'=dh`$ shows this holds if and only if $`h^{-1}sh\in S_z`$, so $`S_{\rho(k)z}=hS_zh^{-1}`$. The map $`d(hS_zh^{-1})\mapsto(dh)S_z`$ is a bijection from $`D/S_{\rho(k)z}`$ onto $`D/S_z`$ (since $`d_2^{-1}d_1\in hS_zh^{-1}\iff(d_2h)^{-1}(d_1h)\in S_z`$, with inverse $`d'S_z\mapsto(d'h^{-1})(hS_zh^{-1})`$), so $`[D:S_{\rho(k)z}]=[D:S_z]`$ and the corresponding summands satisfy $`f_{\rho(k)z}(d)=f_z(dh)`$ independently of coset representatives. Therefore $`e(\rho(k)z)=ez`$. By the [exponent](../definitions/grh_is_exponent.md) property with the trivial element $`1\in T^+`$, $`\ell(ez)=\ell(z)`$ for all $`z\in V`$; combining this with $`e(\rho(k)z)=ez`$ yields $`\ell(\rho(k)z)=\ell(e(\rho(k)z))=\ell(ez)=\ell(z)`$, so $`\ell`$ is $`I(1)`$-invariant.

**Claim.** For every dominant $`d\in T^+`$ and each $`s\in\{1,t\}`$, with $`z=\rho(D_sP_\sigma)y`$,
```math
\ell\bigl(\rho(D_d)z\bigr)=\xi(d)\,\ell(z).
```
By the exponent property it suffices to show $`\ell(\rho(D_d)ez)=\ell(\rho(D_d)z)`$. Since $`\ell\circ\rho(D_d)`$ is linear and $`ez=[D:S_z]^{-1}\cdot\sum_{(a,b)S_z\in D/S_z}\rho(a^{-1}b)z`$ with each $`a^{-1}b\in I(1)`$ and $`[D:S_z]`$ a positive integer, if $`\ell(\rho(D_d)\rho(k)z)=\ell(\rho(D_d)z)`$ for every $`k\in I(1)`$ then all $`[D:S_z]`$ summands equal $`\ell(\rho(D_d)z)`$ and hence $`\ell(\rho(D_d)ez)=\ell(\rho(D_d)z)`$. Thus it suffices to find, for each $`k\in I(1)`$, some $`u\in\mathrm{GL}_N(F)`$ with $`D_duD_d^{-1}\in I(1)`$ and $`\rho(u^{-1}k)z=z`$; then $`I(1)`$-invariance of $`\ell`$ gives $`\ell(\rho(D_d)\rho(k)z)=\ell(\rho(D_duD_d^{-1})\rho(D_d)\rho(u^{-1}k)z)=\ell(\rho(D_d)z)`$.

By the [Iwasawa–Bruhat factorization](grh_exists_iwasawa_bruhat.md) applied to $`k\in I(1)`$, there is an upper unitriangular matrix $`u\in I(1)`$ such that $`(u^{-1}k)_{ij}=0`$ whenever $`i< j`$. Set $`g=u^{-1}k`$; since $`u,k\in I(1)`$ and $`I(1)`$ is a subgroup, $`g\in I(1)`$, and $`g`$ is lower triangular. Recall that $`I(1)`$ consists of those matrices $`h\in\mathrm{GL}_N(\mathcal O_F)`$ with $`v(h_{ij})<1`$ for $`j< i`$ and $`v(h_{ii}-1)<1`$ for all $`i\in I`$, and that a matrix $`h\in\mathrm{GL}_N(F)`$ lies in $`\mathrm{GL}_N(\mathcal O_F)`$ if and only if every entry lies in $`\mathcal O_F`$ and $`\det(h)\in\mathcal O_F^\times`$ (since then $`h^{-1}=(\det h)^{-1}\mathrm{adj}(h)`$ also has entries in $`\mathcal O_F`$).

For the first condition, put $`w=D_duD_d^{-1}`$. Its $`(i,j)`$-entry is $`w_{ij}=(d_i/d_j)u_{ij}`$. Because $`u\in I(1)`$ is upper unitriangular: for $`i=j`$, $`w_{ii}=u_{ii}=1`$, so $`v(w_{ii})=1`$ and $`v(w_{ii}-1)=0<1`$; for $`j< i`$, $`w_{ij}=0`$, so $`v(w_{ij})=0<1`$; and for $`i< j`$, dominance $`d\in T^+`$ gives $`v(d_i)\le v(d_j)`$, i.e., $`v(d_i/d_j)\le 1`$, so $`v(w_{ij})=v(d_i/d_j)\,v(u_{ij})\le 1`$ because $`u\in I(1)\subseteq\mathrm{GL}_N(\mathcal O_F)`$. Moreover, $`\det(w)=\det(D_duD_d^{-1})=\det(u)=1\in\mathcal O_F^\times`$, so $`w\in\mathrm{GL}_N(\mathcal O_F)`$ and therefore $`D_duD_d^{-1}\in I(1)`$.

For the second condition, set $`M=D_sP_\sigma`$ and $`h=M^{-1}gM`$. Since $`(P_\sigma)_{ij}=\delta_{i,\sigma(j)}`$ and $`(P_\sigma^{-1})_{ai}=\delta_{\sigma(a),i}`$, we have $`M_{jb}=s_{\sigma(b)}\delta_{j,\sigma(b)}`$ and $`(M^{-1})_{ai}=(P_\sigma^{-1}D_s^{-1})_{ai}=\delta_{\sigma(a),i}s_{\sigma(a)}^{-1}`$, so the $`(a,b)`$-entry of $`h`$ is
```math
h_{ab}=\sum_{i,j\in I}(M^{-1})_{ai}\,g_{ij}\,M_{jb}=\frac{s_{\sigma(b)}}{s_{\sigma(a)}}\,g_{\sigma(a),\sigma(b)}.
```
Because $`\sigma`$ is a bijection on the linearly ordered set $`I`$, every pair $`(a,b)\in I\times I`$ falls into one of three cases:
- If $`a=b`$ (equivalently $`\sigma(a)=\sigma(b)`$), then $`h_{aa}=g_{\sigma(a),\sigma(a)}`$. Since $`g\in I(1)`$, we have $`v(h_{aa})\le 1`$ and $`v(h_{aa}-1)=v(g_{\sigma(a),\sigma(a)}-1)<1`$ (and $`c(a)< c(a)`$ is false).
- If $`\sigma(a)<\sigma(b)`$, then $`g_{\sigma(a),\sigma(b)}=0`$ because $`g`$ is lower triangular, so $`h_{ab}=0`$ and $`v(h_{ab})=0<1`$.
- If $`\sigma(b)<\sigma(a)`$, then $`v(g_{\sigma(a),\sigma(b)})<1`$ because $`g\in I(1)`$. Since $`v`$ takes values in the multiplicative copy of $`\mathbb Z`$ with zero adjoined, where $`v(\varpi)=\exp(-1)`$ is the largest value strictly below $`1`$, this implies $`v(g_{\sigma(a),\sigma(b)})\le\exp(-1)=v(\varpi)`$. If $`s=1`$, then $`v(s_{\sigma(b)}/s_{\sigma(a)})=1`$ and $`v(h_{ab})=v(g_{\sigma(a),\sigma(b)})\le\exp(-1)<1`$. If $`s=t`$, then by hypothesis either $`v(t_{\sigma(b)})\le v(t_{\sigma(a)})`$, giving $`v(t_{\sigma(b)}/t_{\sigma(a)})\le 1`$ and hence $`v(h_{ab})\le\exp(-1)<1`$; or else $`c(a)\le c(b)`$ (so $`c(b)< c(a)`$ does not hold) and $`v(t_{\sigma(b)})\le v(t_{\sigma(a)})\,v(\varpi)^{-1}`$, giving $`v(t_{\sigma(b)}/t_{\sigma(a)})\le v(\varpi)^{-1}`$ and hence $`v(h_{ab})\le v(\varpi)^{-1}v(\varpi)=1`$. Thus in every case $`v(h_{ab})\le\exp(-\mathbf 1_{\{c(b)< c(a)\}})`$, which is at most $`1`$ and is strictly below $`1`$ whenever $`c(b)< c(a)`$.

Hence every entry of $`h`$ lies in $`\mathcal O_F`$, and $`\det(h)=\det(M^{-1}gM)=\det(g)\in\mathcal O_F^\times`$ since $`g\in I(1)\subseteq\mathrm{GL}_N(\mathcal O_F)`$. Therefore $`h\in\mathrm{GL}_N(\mathcal O_F)`$, so $`h\in\mathcal P_c`$ with $`v(h_{aa}-1)<1`$ for all $`a\in I`$. By the hypothesis on $`K`$, $`M^{-1}gM=h\in K`$. Since $`y\in V^K`$, this gives $`\rho(M^{-1}gM)y=y`$, and hence $`\rho(u^{-1}k)z=\rho(g)\rho(M)y=\rho(M)\rho(M^{-1}gM)y=\rho(M)y=z`$, proving the claim.

Now let $`s'_i=\varpi^{-i}`$ for $`i\in I`$, so that $`v(s'_i)=v(\varpi)^{-i}=\exp(i)`$. For each $`i\in I`$, $`t_i\in F^\times`$, so $`v(t_i)=\exp(a_i)`$ for a unique $`a_i\in\mathbb Z`$. Set $`m=\max_{i,j\in I}(a_i-a_j)`$; since $`I`$ is finite and nonempty ($`N\ge 1`$), $`m`$ is a well-defined integer with $`m\ge a_0-a_0=0`$. For all $`i\le j`$ in $`I`$, $`v((s'^m)_i)=\exp(mi)\le\exp(mj)=v((s'^m)_j)`$, so $`s'^m\in T^+`$. Moreover, for $`i< j`$ in $`I`$ we have $`j-i\ge 1`$, so $`(mj+a_j)-(mi+a_i)=m(j-i)-(a_i-a_j)\ge m-(a_i-a_j)\ge 0`$, whence $`v((s'^mt)_i)=\exp(mi+a_i)\le\exp(mj+a_j)=v((s'^mt)_j)`$; equality holds for $`i=j`$, so $`s'^mt\in T^+`$. Applying the claim with $`d=s'^mt`$, $`s=1`$ (using $`D_{s'^mt}=D_{s'^m}D_t`$ and multiplicativity of $`\rho`$), and then with $`d=s'^m`$, $`s=t`$, gives
```math
\xi(s'^mt)\,\ell\bigl(\rho(P_\sigma)y\bigr)=\ell\bigl(\rho(D_{s'^mt})\rho(P_\sigma)y\bigr)=\ell\bigl(\rho(D_{s'^m})\rho(D_tP_\sigma)y\bigr)=\xi(s'^m)\,\ell\bigl(\rho(D_tP_\sigma)y\bigr).
```
Since $`\xi\colon(F^\times)^I\to\mathbb C^\times`$ is a homomorphism, $`\xi(s'^mt)=\xi(s'^m)\xi(t)`$ with $`\xi(s'^m)\neq 0`$; dividing both sides by $`\xi(s'^m)`$ gives the statement.

## Formalization

```lean
lemma IsExponent.apply_monomial_translate {ρ : Rep ℂ (GL (Fin N) F)} [IsSmoothRep ρ.ρ] (hϖ : v ϖ.1 =
  exp (-1)) {y ξ l t K c} (hl : IsExponent ρ ξ l) (hz : y ∈ levelSpace ρ.ρ K) (o : ∀ {g},
  g ∈ blockParahoric c ∧ (∀ i, v (g i i - 1) < 1) → g ∈
  K) σ (H : ∀ a b, σ b < σ a → v (t (σ b)).1 ≤ v (t (σ a)).1 ∨ c a.1 ≤ c b.1 ∧ v (t (σ b)).1 ≤ v
  (t (σ a)).1 * exp 1) : l (ρ (diagGL t * permGL σ) y) = ξ t * l (ρ (permGL σ) y) :=
```
