---
type: definition
title: "Definition (the normalized period Omega_E)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.6, (II.54), p. 49"
depends_on: [twisted_prime_sum_g_chi, cm_field_e]
tags: [part-ii, size, periods]
---

# Definition (the normalized period Omega_E)

Let $\mathrm{rd}_E=|\mathrm{disc}\,E|^{1/[E:\mathbb Q]}$ be the root discriminant of the field $E$ and $v=\mathrm{rd}_E/2$. The normalized period $\Omega_E$ is the positive number with

$$
\log\Omega_E=\gamma+\log\pi-\log v-c_{\chi_d}=\gamma+\log(2\pi/\mathrm{rd}_E)-c_{\chi_d}.
$$

The source calls this the Chowla–Selberg identity in the form used; in the Lean file [16] the statement is that a curve and a normalisation exist for which it holds. For the CM elliptic curve with CM by $\mathbb Q(\sqrt{-d})$ the analogous identity with $v=\sqrt d/2$ is Kronecker's limit formula, and $\log\Omega_E+\log(\mathrm{rd}_E/2)=\log\Omega+\log(\sqrt d/2)$.
