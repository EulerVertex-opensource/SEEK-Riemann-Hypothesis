---
type: definition
title: "Definition (Nayak–Sastry specified Verdier isomorphism)"
status: draft
source:
  kind: paper
  paper_id: nayak_sastry_duality_transitivity_ii
  location: "§3.1, (3.1.1)–(3.1.4) and Definition 3.1.5, pp. 12–13; ingredients (2.1.1)–(2.1.3), p. 11 (printed page = PDF page) (checked 2026-12-01)"
depends_on: ["lib_ns_ordinary_duality"]
tags: [batch13_source_registration, coherent_duality, primary_source]
---

## Statement

Let $`f:X\to Y`$ be separated smooth of finite type between ordinary noetherian schemes, of pure relative dimension $`r\ge0`$. Use the [ordinary exceptional-pullback convention](lib_ns_ordinary_duality.md). Put $`\omega_f=\bigwedge^r\Omega^1_{X/Y}`$ and $`\omega_f^\#=H^{-r}(f^!\mathcal O_Y)`$. Let $`\Delta:X\hookrightarrow X\times_YX`$ be the diagonal, $`p_1,p_2`$ the projections, and $`N_\Delta=(I_\Delta/I_\Delta^2)^\vee`$ its normal bundle, where $`I_\Delta`$ is the ideal sheaf of the diagonal. Define $`\Delta^\triangle(-)=L\Delta^*(-)\otimes^{\mathbf L}\det(N_\Delta)[-r]`$.

The pairing (3.1.1) is the composite

```math
f^!\mathcal O_Y\otimes^{\mathbf L}\det(N_\Delta)[-r]
\simeq\Delta^\triangle p_2^*f^!\mathcal O_Y
\simeq\Delta^\triangle p_1^!\mathcal O_X
\xrightarrow{\eta'_\Delta}\Delta^!p_1^!\mathcal O_X
\simeq\mathcal O_X.
```

Here the middle comparison is flat base change (2.1.1), $`\eta'_\Delta`$ is the fundamental local isomorphism (2.1.3), and the last comparison uses $`p_1\Delta=\mathrm{id}_X`$. Since $`\det(N_\Delta)=\omega_f^\vee`$, its degree-zero pairing is $`\omega_f^\#\otimes\omega_f^\vee\to\mathcal O_X`$. The induced map $`\bar v_f:\omega_f\xrightarrow{\sim}\omega_f^\#`$ defines $`v_f=\bar v_f[r]:\omega_f[r]\xrightarrow{\sim}f^!\mathcal O_Y`$. This particular map, fixed by the diagonal construction, is the Verdier isomorphism used below.
