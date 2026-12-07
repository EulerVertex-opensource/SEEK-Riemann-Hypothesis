---
type: definition
title: "Labelled columns of Galois representations"
status: draft
depends_on: [grh_poly_kills_at, grh_is_column, grh_is_labelled_at_2, grh_faithful_char, grh_padic_iso, grh_aux_pair_2, grh_is_trace_nondeg, grh_conj_gal_2, grh_is_finite_type_at, grh_has_jumps_at, grh_is_good_at, grh_is_tame_exponent, grh_linear_frob, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLabelledColumn"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "114-116"
  statement_hash: "932856787c8d"
  proof_hash: "d64bf8698641"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Fix a prime $`\ell`$, the [chosen ring isomorphism](grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$, an [admissible parameter pair](grh_parameters_2.md) $`P=(N_0,d)`$, and an [admissible datum](grh_data_2.md) $`D`$ over $`P`$. Let $`E`$ be the [CM field attached](grh_data_e.md) to $`D`$ at its exponent $`s`$, viewed inside the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$ via the project's chosen embedding, and write $`G_E=\mathrm{Gal}(\Omega/E)`$. Let $`r,n,m`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. For each $`i\in I_{\mathrm{ch}}`$, the chosen index set of $`O`$, write $`w_i=w^{\mathrm{ch}}_i`$ for the chosen place and let $`\kappa_i`$ be the residue field of the completion of $`E`$ at $`w_i`$. Fix $`k\in\mathbb N`$, a function $`J`$ assigning a finite multiset of integers to every ring embedding $`E\to\mathbb C`$, a family of polynomials $`c_i\in\kappa_i[X]`$, a set $`S`$ of finite places of $`E`$, and a group homomorphism $`R\colon G_E\to\mathrm{GL}_m(\overline{\mathbb Q}_\ell)`$.

We say that $`R`$ is a labelled column (for $`O`$, $`c`$, $`k`$, $`J`$ and $`S`$) if the following two conditions hold. The first is that $`R`$ is a [conjugate self-dual column of level](grh_is_column.md) $`S`$ for $`k`$ and $`J`$. It requires $`R`$ to be continuous and the [trace form to be nondegenerate on the span](grh_is_trace_nondeg.md) of $`R(G_E)`$. For every $`g\in G_E`$ it requires

```math
\mathrm{tr}R(g^{\mathsf c})
=\chi_{\ell,\overline{\mathbb Q}_\ell}^{-1}(g)^{\max(k-1,0)}\mathrm{tr}R(g^{-1}),
```

where the exponent uses natural-number subtraction as in item 7 of the [total-function conventions](grh_formalization_conventions.md), $`g\mapsto g^{\mathsf c}`$ is [conjugation by complex conjugation](grh_conj_gal_2.md) and $`\chi_{\ell,\overline{\mathbb Q}_\ell}^{-1}`$ is the inverse cyclotomic character. Let $`S_\ell`$ be the finite places of $`E`$ whose prime ideals contain $`\ell`$, and let $`S_g`$ be the finite places whose prime ideals contain $`g_0`$ or $`g_1`$, the two level primes of $`D`$. For every finite place $`v`$ outside $`S\setminus(S_\ell\cup S_g)`$ and every valuation subring $`A`$ of $`\Omega`$ lying over $`v`$, it requires that $`R`$ [is of finite type](grh_is_finite_type_at.md) at $`A`$ and that $`R`$ [has Hodge–Tate jumps](grh_has_jumps_at.md) $`J`$ at $`A`$. At each such $`v\notin S_g`$ it also requires that $`R`$ [is good](grh_is_good_at.md) at $`A`$. The finite-type condition says that if $`\ell`$ has valuation $`1`$ at $`A`$, then $`R(s)=1`$ for all inertia elements $`s`$ sufficiently near the identity. It also requires potential crystallinity along every $`\ell`$-adic embedding $`L\in\mathrm{Emb}_\ell(A)`$ inducing $`A`$. The jump condition prescribes the Hodge–Tate jumps with multiplicity by $`J`$ at every compatible embedding. The good condition requires triviality on all inertia when $`\ell`$ has valuation $`1`$ at $`A`$, and crystallinity along every $`L\in\mathrm{Emb}_\ell(A)`$.

The second condition, that the polynomials attached to $`c`$ are [labelled at](grh_is_labelled_at_2.md) the chosen places, quantifies over every $`i\in I_{\mathrm{ch}}`$ and every valuation subring $`A`$ of $`\Omega`$. Set $`K_i=\overline{\kappa_i}`$, let $`\omega_{\kappa_i}\colon K_i\to\mathbb C`$ be the [chosen multiplicative character](grh_faithful_char.md) (chosen for injectivity by item 21 of the [total-function conventions](grh_formalization_conventions.md)), and put $`f=|r|!`$. For every $`s\in G_E`$ and every $`a\in\mathbb N`$ that is a [tame exponent](grh_is_tame_exponent.md) of $`s`$ at $`A`$ (for the place $`w_i`$, the character $`\omega_{\kappa_i}`$ and $`f`$), it requires that the polynomial

```math
F_{i,a}(X)=\prod_{x\in\mathrm{roots}_{K_i}(c_i)}\bigl(X-\iota_\ell((\omega_{\kappa_i}^a)(x))\bigr)
```

[annihilates](grh_poly_kills_at.md) $`R`$ at $`(A,s)`$. Here $`\mathrm{roots}_{K_i}(c_i)`$ is the multiset of roots of $`c_i`$ after extending coefficients to $`K_i`$, counted with multiplicity. If $`c_i=0`$, its root multiset is empty by item 20 of the [total-function conventions](grh_formalization_conventions.md), so $`F_{i,a}=1`$. The power $`\omega_{\kappa_i}^a`$ is taken in the monoid of multiplicative characters before evaluation at $`x`$. In particular, $`\omega_{\kappa_i}^0`$ is $`1`$ on $`K_i^\times`$ and $`0`$ at zero.

The tame-exponent premise means that $`A`$ lies over $`w_i`$, $`f\ne0`$, and $`s`$ belongs to inertia at $`A`$. With $`q_i=|\kappa_i|`$ and $`N=q_i^f-1`$, it also requires a ring homomorphism $`\varphi\colon\mathcal O_\Omega\to K_i`$, an element $`\varpi\in E`$, an element $`z\in\Omega`$, and an element $`u\in\mathcal O_\Omega`$. The kernel of $`\varphi`$ must contain the centre $`\mathfrak m_A\cap\mathcal O_\Omega`$ of $`A`$, and on $`\mathcal O_E`$ the map $`\varphi`$ must agree with reduction to $`\kappa_i`$ followed by inclusion into $`K_i`$. The element $`\varpi`$ must be a uniformiser for the valuation of $`A`$ restricted to $`E`$, and the witnesses must satisfy

```math
z^N=\varpi,\qquad u=s(z)/z,\qquad \omega_{\kappa_i}(\varphi(u))=\exp(2\pi\mathrm{i}/N)^a.
```

The annihilation condition has two clauses. If $`\ell`$ has valuation $`1`$ at $`A`$ in the multiplicative convention, then $`F_{i,a}(R(s))=0`$ by matrix polynomial evaluation. For every $`L=(e_L,j_L)\in\mathrm{Emb}_\ell(A)`$ and every $`b\in\mathbb N`$, if $`s`$ lies in the decomposition group $`D_A`$ at $`A`$ and $`(j_L(s),b)`$ is a Weil pair, then the restriction of $`R`$ to $`D_A`$ is potentially crystalline and $`F_{i,a}`$ annihilates the [linear Frobenius](grh_linear_frob.md) $`\beta_{s,b}`$ along $`L`$. Here the Weil-pair condition says that the inverse of the indicated Galois element acts on the residue field by the $`\ell^b`$-power Frobenius, and the annihilation is polynomial evaluation on $`B_{\mathrm{cris}}\otimes_{\mathbb Z_\ell}(\overline{\mathbb Q}_\ell)^m`$ with coefficients acting on the vector factor.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L114-L116)

```lean
/-- R is a column (`IsColumn`) for k of type J and level S, and inertia at each chosen place
of O is killed through the tame characters given by the roots of its label c. -/
structure IsLabelledColumn extends IsColumn (n := m) D k J S R where
  labelled ⦃i A⦄ : IsLabelledAt A (faithfulChar (ResField (O.chosenPlace i))) (card r).factorial
    (PolyKillsAt R A) (c i)
```
