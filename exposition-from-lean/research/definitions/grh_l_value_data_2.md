---
type: definition
title: "Twisted L-value data of a pair and a tame character"
status: draft
depends_on: [grh_data_pair, grh_data_tame_char, grh_has_lift_rank, grh_data_level_places, grh_l_value_data, grh_has_weight, grh_data_2, grh_is_chosen, grh_pi_g_bar]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.Pair.lValueData"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "242-244"
uses_definitions: []
---

## Statement

Let $`P`$ be admissible parameters and $`D`$ admissible data for $`P`$, with CM field $`E`$ and set $`\Phi`$ of infinite places. Let $`p=(\nu,c,\psi_p,z)`$ be a [pair](grh_data_pair.md) of $`D`$, let $`n`$ be a finite index set such that $`p`$ [has lift rank](grh_has_lift_rank.md) $`n`$ (that is, $`|n|=2z`$ and $`z\ge2`$), and let $`\vartheta`$ be a [weight-zero tame character](grh_data_tame_char.md) for $`D`$, with underlying character $`\mu_\vartheta`$, finite set of places $`Q_\vartheta`$ and residue characters $`\psi_\vartheta`$.

The twisted L-value data $`X_\vartheta`$ of $`p`$ and $`\vartheta`$ is the following [level, jet, and character datum for a definite unitary lift](grh_l_value_data.md) over $`E`$ indexed by $`n`$:

- its level places are the [level places](grh_data_level_places.md) $`\mathsf P_\vartheta`$ of $`\vartheta`$, whose chosen-place index set consists of pairs $`(i,w)`$ with $`i\in\{0,1\}`$, $`\overline{\pi_G}\in w`$, and $`g_i\in w`$ (where $`g_0,g_1`$ are the level primes of $`D`$, $`\overline{\pi_G}`$ is the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$, and finite places $`w`$ are identified with nonzero prime ideals of $`\mathcal O_E`$), and whose twist-place index set is $`Q_\vartheta`$, both mapping to their underlying finite places;
- its jet degree at $`\tau\in\Phi`$ is $`c(\tau)-z\in\mathbb N`$ (which is nonnegative because $`z\le c(\tau)`$ by the definition of a pair);
- its character is $`\nu\,\mu_\vartheta`$, with residue characters $`\psi_w=\psi_{p,w}\,\psi_{\vartheta,w}`$ at every finite place $`w`$.

The datum requires three facts, which hold here. First, since $`|n|=2z`$ and $`z\le c(\tau)`$ for every $`\tau\in\Phi`$, we have $`\lfloor|n|/2\rfloor=z`$ and hence $`-\bigl((c(\tau)-z)+\lfloor|n|/2\rfloor\bigr)=-c(\tau)`$. Because $`\nu`$ has weight $`-c`$ with tame part $`\psi_p`$ and $`\mu_\vartheta`$ has weight $`0`$ with tame part $`\psi_\vartheta`$, the set $`\{w:\psi_{p,w}\psi_{\vartheta,w}\ne1\}\subseteq\{w:\psi_{p,w}\ne1\}\cup\{w:\psi_{\vartheta,w}\ne1\}`$ is finite, and multiplying the defining formulas for $`\nu(u)`$ and $`\mu_\vartheta(u)`$ on norm-one adeles $`u=((u_\tau)_{\tau\in\Phi},u_f)`$ with integral finite part $`u_f\in\widehat{\mathcal O}_E`$ (noting $`u_\tau\ne0`$ so $`u_\tau^{-c(\tau)}u_\tau^0=u_\tau^{-c(\tau)}`$, and $`\mathrm{red}_w(u_f)\in k_w^\times`$ so trivial residue characters evaluate to $`1`$ and the finite-support products multiply factorwise) shows that $`\nu\mu_\vartheta`$ [has weight](grh_has_weight.md) $`-c`$ with tame part $`(\psi_w)_w`$. Second, $`|n|=2z\ge4>1`$ because $`z\ge2`$.

Third, $`\psi_w=1`$ at every finite place $`w`$ outside the level places of $`\mathsf P_\vartheta`$. To see this, let $`K=\mathbb Q(i\sqrt d)`$ be the quadratic field of $`P`$, let $`\iota\colon\mathcal O_K\to\mathcal O_E`$ be the canonical ring homomorphism induced by the field inclusion $`K\to E`$, and let $`\pi_G\in\mathcal O_K`$ be the level element of the [admissible data](grh_data_2.md) $`D`$. Write $`b=\overline{\pi_G}=\overline{\iota(\pi_G)}\in\mathcal O_E`$. By the norm identity in the definition of $`D`$, we have $`\pi_G\,\overline{\pi_G}=g_0g_1`$ in $`\mathcal O_K`$. Since $`K`$ and $`E`$ are CM fields, the field inclusion $`K\to E`$ commutes with CM complex conjugation (as CM conjugation acts as complex conjugation under every complex embedding of $`E`$, and hence under its restriction to $`K`$); restricting to rings of integers gives $`\iota(\overline{\pi_G})=\overline{\iota(\pi_G)}=b`$ and $`\bar b=\iota(\pi_G)`$. Applying $`\iota`$ to $`\pi_G\,\overline{\pi_G}=g_0g_1`$ therefore yields

```math
b\,\bar b=\overline{\iota(\pi_G)}\,\iota(\pi_G)=\iota(\overline{\pi_G})\,\iota(\pi_G)=\iota(\overline{\pi_G}\,\pi_G)=\iota(g_0g_1)=g_0g_1
```

in $`\mathcal O_E`$, where $`g_0,g_1`$ are viewed in $`\mathcal O_E`$. Now let $`w`$ be a finite place of $`E`$. If $`w`$ is [chosen](grh_is_chosen.md), then $`b\in w`$, so $`g_0g_1=b\,\bar b\in w`$ because $`w`$ is an ideal; since $`w`$ is a prime ideal of $`\mathcal O_E`$, there exists $`i\in\{0,1\}`$ with $`g_i\in w`$. Thus $`(i,w)`$ belongs to the chosen-place index set of $`\mathsf P_\vartheta`$, and its image $`w`$ lies in the set of level places of $`\mathsf P_\vartheta`$. Consequently, every finite place $`w`$ outside the level places of $`\mathsf P_\vartheta`$ is neither chosen nor in $`Q_\vartheta`$; by the definitions of $`p`$ and $`\vartheta`$ we therefore have $`\psi_{p,w}=1`$ and $`\psi_{\vartheta,w}=1`$, and hence $`\psi_w=\psi_{p,w}\,\psi_{\vartheta,w}=1`$.
