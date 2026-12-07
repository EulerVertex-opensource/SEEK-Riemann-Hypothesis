---
type: lemma
title: "Number of infinite places in the cyclotomic tower"
status: draft
source:
  kind: note
depends_on: [grh_expand_tower_deg_cyclotomic, grh_irreducible_cyclotomic]
uses_definitions: [grh_parameters_e, grh_tower_deg, grh_place_mul_equiv, grh_parameters_2, grh_gal_of_place, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.card_infinitePlace_E"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "168-170"
  statement_hash: "a32681f68864"
  proof_hash: "7ea6c70e2f23"
---

## Statement

Let $`P`$ be a parameter record consisting of natural numbers $`N_0,d`$ satisfying

```math
18480\mid N_0,\qquad d\text{ is prime},\qquad N_0\mid 2(d+1),\qquad N_0\nmid d+1.
```

Write $`K=K_P=\mathbb Q(i\sqrt d)`$ for the number field specified by the construction. For every $`s\in\mathbb N`$, put

```math
t_s=3^{\ell(s)+5}2^s,\qquad N_1=N_0t_s,
```

where $`\ell(0)=0`$ and, for $`s\ge1`$, $`\ell(s)=\lfloor\log_3s\rfloor`$. Let $`E_s=\bigl(E(P,\cdot)\bigr)(s)`$ be the splitting field over $`K`$ of the $`N_1`$-th cyclotomic polynomial. Then

```math
\#V^{\infty}(E_s)=t_s\varphi(N_0),
```

where $`\varphi`$ is Euler’s totient function and infinite places are the absolute values induced by embeddings into $`\mathbb C`$. Conjugate complex embeddings determine the same place.

## Proof

Fix $`P`$ and $`s`$. We have $`N_0>0`$ since $`N_0\mid 2(d+1)`$ and $`2(d+1)>0`$. Since $`18480\mid N_0`$, both $`2`$ and $`3`$ divide $`N_0`$ and $`16\mid N_0`$ gives $`d\equiv 7\pmod 8`$. The prime $`d`$ therefore divides neither $`N_0`$ nor $`t_s`$, so $`d\nmid N_1`$.

Let $`L=\mathbb Q(\zeta_{N_1})`$. The reduction of $`X^{N_1}-1`$ modulo $`d`$ is squarefree, since it is coprime to its derivative. Its monic factor $`\Phi_{N_1}(X)`$ is therefore squarefree modulo $`d`$, so $`d`$ does not divide the discriminant of the order $`\mathbb Z[\zeta_{N_1}]`$ or of $`L`$. Thus $`L/\mathbb Q`$ is unramified at $`d`$. On the other hand $`X^2+d`$ is Eisenstein at $`d`$, so $`K/\mathbb Q`$ is ramified there. Since $`K`$ is quadratic, $`K\cap L=\mathbb Q`$.

The field $`E_s=KL`$ is totally imaginary since it contains $`K`$. Complex embeddings occur in distinct conjugate pairs, with each pair inducing one infinite place. Therefore

```math
\#V^\infty(E_s)=[E_s:\mathbb Q]/2=[E_s:K]=[L:\mathbb Q]=\varphi(N_1).
```

The degree equality over $`K`$ follows from $`[KL:L]=2`$ and the tower law. Multiplying $`N_0`$ by $`t_s=3^{\ell(s)+5}2^s`$ adds no prime divisors. Euler's product formula gives

```math
\varphi(N_1)=N_1\prod_{p\mid N_1}(1-1/p)=t_s\varphi(N_0),
```

as required for every $`s`$, including $`s=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L168-L170)

```lean
lemma Parameters.card_infinitePlace_E s : numInfPlaces (P.E s) =
  towerDeg s * P.N₀.totient := by simp [mul_comm, card_congr (placeMulEquiv ..).1,
  ← natDegree_cyclotomic _ ℂ, ← expand_towerDeg_cyclotomic, natDegree_expand]
```
