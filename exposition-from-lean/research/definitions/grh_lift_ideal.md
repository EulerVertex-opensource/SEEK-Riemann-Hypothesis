---
type: definition
title: "Lifting ideal for a pairing side at a given letter and level"
status: draft
depends_on: [grh_pairing_side, grh_with_exponents, grh_std_exponent, grh_proj_triv, grh_triv_lattice, grh_letter_proj, grh_letter_teich, grh_in_class, grh_ext_lattice, grh_frob_e, grh_kisin_ainf, grh_kisin_loc_ainf, grh_step_back]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.liftIdeal"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "62-64"
  statement_hash: "d1364f223e84"
  proof_hash: "222b10fad1ca"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Write $`f`$ for the residue degree of $`k`$ and $`q=p^f-1`$. The letters are the nonzero elements of the chart's copy of $`\mathbb F_{p^f}`$ in $`\mathcal O_C^\flat`$. Write $`[j]`$ for the [Teichmüller lift](grh_letter_teich.md) of a letter $`j`$. Fix a coefficient datum for $`k`$ consisting of a characteristic-zero discrete valuation ring $`\mathcal O`$ that is a finite free $`\mathbb Z_p`$-algebra with finite quotients by nonzero ideals, and a distinguished $`\zeta\in\mathcal O`$ satisfying $`\zeta^q=1`$. Put $`A_{\inf}=W(\mathcal O_C^\flat)`$ and $`W=W(C^\flat)`$, where $`W(-)`$ denotes $`p`$-typical Witt vectors, $`\mathcal O_C^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$, and $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$.

Let $`S`$ be a [pairing side](grh_pairing_side.md) for this coefficient datum. Its kernel jump lattice $`Y`$ is a finite free $`\mathcal O`$-module with its compatible $`\mathbb Z_p`$-module structure and an $`\mathcal O`$-linear $`\Gamma`$-representation $`\rho`$. Its jump data consist of finite subsets $`U_j\subseteq\mathbb Z`$ for every letter $`j`$ and $`J_\gamma\subseteq\mathbb Z`$ for every $`\mathbb Z_p`$-algebra map $`\gamma\colon\mathcal O\to\mathbb C_p`$. It is required that $`Y`$ [lies in its class](grh_in_class.md): $`Y`$ is crystalline on the chart subgroup $`\Gamma'`$ and its jumps at $`\gamma`$ lie in $`J_\gamma`$. One has $`J_\gamma\subseteq U_j`$ whenever $`\gamma(\zeta)=\theta([j])`$. The side also consists of a finite free $`\mathcal O`$-module $`C`$ with compatible $`\mathbb Z_p`$-module structure and an $`\mathcal O`$-linear $`\Gamma`$-representation, an $`\mathcal O`$-linear map $`\alpha\colon C\to Z^1_f(Y)`$, and the condition $`0\in U_j`$ for every letter $`j`$. Here $`Z^1_f(Y)`$ consists of the maps $`c\colon\Gamma\to Y`$ for which there exists $`v\in B_{\mathrm{cris}}\otimes_{\mathbb Z_p}Y`$ such that $`1\otimes c(g)=g\cdot v-v`$ for every $`g\in\Gamma`$, with the diagonal action through $`\Gamma\to G_p`$ and $`\rho`$.

Let $`T=L^{\mathrm{ext}}_S`$ be the [extension jump lattice](grh_ext_lattice.md) on $`Y\times C`$ with action $`g\cdot(y,e)=(\rho(g)y+\alpha(e)(g),e)`$, letter sets $`U_j`$, and embedding jump bounds $`J_\gamma\cup\{0\}`$. Let $`C_0=L^{\mathrm{triv}}_S`$ be the [trivial-action jump lattice](grh_triv_lattice.md) on the carrier of $`C`$ with trivial $`\Gamma`$-action and jump sets $`\{0\}`$ at every letter and embedding. Both use the same coefficient datum and the same $`\zeta`$. For $`X=T,C_0`$ put $`V_X=W\otimes_{\mathbb Z_p}X`$, with $`A_{\inf}`$ acting through the first factor. Let $`\pi_W\colon V_T\to V_{C_0}`$ be the $`W`$-linear map induced by the [projection](grh_proj_triv.md) $`\pi_S\colon(y,e)\mapsto e`$. For each letter $`j`$, define the [letter projection](grh_letter_proj.md)

```math
\mathrm{pr}_j^X=q^{-1}\sum_{m=0}^{q-1}\bigl([j]^{-1}(1\otimes m_\zeta)\bigr)^m,
```

where $`m_\zeta`$ is multiplication by $`\zeta`$ on $`X`$, the powers are powers under composition, and $`q^{-1}`$ is the inverse of $`q`$ in $`\mathbb Z_p`$. Put

```math
N_i=\mathrm{pr}_i^{C_0}\!\left(\mathrm{span}_{A_{\inf}}\{1\otimes e:e\in C_0\}\right)\subseteq V_{C_0}.
```

For $`r,\ell\in\mathbb N`$ and a letter $`i`$, define $`M_{i,\ell}\subseteq V_T`$ by the following conditions on $`x\in V_T`$. First, some finite product, possibly empty, of the [Frobenius iterates](grh_frob_e.md) $`\varphi^a(E)\in A_{\inf}`$ of the chart element, for $`a\in\mathbb N`$, must multiply $`x`$ into the [Kisin module](grh_kisin_ainf.md) $`\mathfrak M_{\inf}(T)`$. This is membership in the [saturation](grh_kisin_loc_ainf.md) $`\mathfrak M_{\inf}^{\mathrm{loc}}(T)`$. Second, $`(1\otimes m_\zeta)x=[i]x`$. Third, for every $`a\in\mathbb N`$, then every $`u\in U_{i^{p^{-a}}}`$, and then every form $`\mu`$ of type $`(i^{p^{-a}},u)`$ on $`T`$, one has

```math
\mu(\varphi^{-a}x)\in t^{c_\ell(a,u)}B_{\mathrm{dR}}^+,
\qquad
c_\ell(a,u)=\begin{cases}0,&a<\ell,\\-u,&a\ge\ell.\end{cases}
```

Here $`i^{p^{-a}}`$ is the letter $`i`$ [stepped back](grh_step_back.md) $`a`$ times under the letter Frobenius $`j\mapsto j^p`$, and $`\varphi^{-a}`$ acts on the Witt-vector factor of $`V_T`$. A form of type $`(j,u)`$ is an $`A_{\inf}`$-linear map $`\mu\colon V_T\to B_{\mathrm{dR}}`$ that is $`\Gamma'`$-equivariant on the elements $`1\otimes y`$ for $`y\in T`$ and satisfies $`\mu(\mathrm{pr}_j^T(1\otimes y))\in t^{-u}B_{\mathrm{dR}}^+`$ for every $`y\in T`$. The filtration step $`t^d B_{\mathrm{dR}}^+`$ is taken inside $`B_{\mathrm{dR}}`$ using the integer power of the period $`t`$.

We write $`I_{r,\ell}(i)`$ for the lifting ideal of $`S`$ at $`(r,\ell,i)`$:

```math
I_{r,\ell}(i)
=(r\cdot 1_{A_{\inf}})A_{\inf}
+\{b\in A_{\inf}:\forall v\in N_i,\ b\cdot v\in\pi_W(M_{i,\ell})\}.
```

The sum is the sum of ideals in $`A_{\inf}`$. The images defining $`N_i`$ and $`\pi_W(M_{i,\ell})`$ use the displayed maps with scalars restricted to $`A_{\inf}`$. The principal summand is zero when $`r=0`$. When $`\ell=0`$, the exponent is $`-u`$ at every index $`a`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L62-L64)

```lean
/-- The ideal of A_inf generated by r and the a that multiply the letter-i part of A_inf ⊗ C
into the image of the extension's module of standard exponents of level l. -/
noncomputable def liftIdeal (S : PairingSide O) (r l : ℕ) i :=
  span {↑r} ⊔ ((withExponents i (stdExponent l)).map (S.projTriv.wittMap.restrictScalars _)).colon
  (S.trivLattice.ainfLattice.map ((letterProj i).restrictScalars _))
```
