# Triviality of the Finite-Shock de Sitter Observer Commutant (PC-7985)

## Main Result and Conventions

In the vacuum model of Cui and Kolchmeyer [1, §§2.2, 3.2.1, 4.1], **every finite $x < 0$ satisfies $\mathcal{A}_x' = \mathbb{C} 1$ and $\mathcal{A}_x = B(H_A \otimes H_B)$**. This proves Conjecture 1 of [1], resolving PC-7985 for the two-copy chiral matter algebra with a classical clock.

The key mechanism recovers arbitrary outward translations of the late half-line algebra. Conjugating a dressed late observable by an adjoint pair of early operators translated far into the early half-line produces, in the weak operator limit, a convolution of the early spectral measure with the vacuum spectral measure of the early operator. Cyclicity of the early vacuum then concentrates that measure at any prescribed nonnegative momentum, with operator norms controlled only by the vacuum vector norm rather than the operator norms of the approximating early elements.

Set $Q_j = -P_j \ge 0$, $U_j(t) = e^{itQ_j}$, and $\alpha_t^j = \operatorname{Ad} U_j(t)$, where $\operatorname{Ad} V(X) = V X V^*$. In [1, §2.2.1], $e^{itP}$ maps a field at $u$ to $u - t$, so $U_j(t)$ shifts support by $+t$. Write $M = \mathcal{A}_{0,A}$ and $N = \mathcal{A}_{0,B}$ for the bounded half-line von Neumann algebras supported on $U > 0$ and $V < 0$, respectively. Then

$$\alpha_t^A(M) \subseteq M \quad (t \ge 0), \qquad \alpha_t^B(N) \subseteq N \quad (t \le 0). \tag{1}$$

Define $S = \exp(i x P_A \otimes P_B) = \exp(i x Q_A \otimes Q_B)$ and $S^{1/2} = \exp(i x Q_A \otimes Q_B / 2)$ by joint spectral calculus. Under the dressing of [1, §2.2.2],

$$\mathcal{R} = S^{-1/2} \mathcal{A}_x S^{1/2} = \big((M \otimes 1) \cup \{D(b) : b \in N\}\big)'', \qquad D(b) = S^*(1 \otimes b)S. \tag{2}$$

We use only the following one-copy inputs from [1]:

- **Cyclic-separating vacua:** The unit vacua $\Omega_A \in H_A$ and $\Omega_B \in H_B$ are cyclic and separating for $M$ and $N$, respectively ([1, §3.2.1]). In particular $M'\Omega_A$ is dense in $H_A$: the orthogonal projection onto $\overline{M'\Omega_A}$ belongs to $M$ and fixes $\Omega_A$, so separation forces it to equal $1$.
- **Positive energy and unique vacuum:** In each nontrivial copy, $Q_j$ has spectrum $[0, \infty)$ with $\ker Q_j = \mathbb{C}\Omega_j$ and absolutely continuous spectrum on $\Omega_j^\perp$ (with spectral measure $dq / (2\pi q)$ on $q = -P > 0$ in each nonidentity sector, [1, §2.2.1]). In particular, by Cauchy–Schwarz and the Riemann–Lebesgue lemma,
  $$U_j(t) \longrightarrow |\Omega_j\rangle\langle\Omega_j| \quad \text{weakly as } t \to +\infty. \tag{3}$$
  If the common theory is one-dimensional (vacuum only), then $\mathcal{A}_x = B(H_A \otimes H_B)$ holds immediately.

No spectral-support hypothesis on a putative commutant vector is assumed. Section 5 gives an independent Cesàro-average strengthening that drops absolute continuity of $Q_j$ entirely and deduces unboundedness of $\sigma(Q_j)$ directly from (1) and separation.

---

## 1. Weak Spectral Convolution Limit on the Early Half-Line

Suppress the subscript $A$ in this section. Let $E$ be the spectral measure of $Q$, and write $\mu_\xi(L) = \langle \xi, E(L)\xi \rangle$ with inner products linear in the second slot. Fix $a \in M$ and set $a_t = \alpha_t(a)$. We prove that for every $\xi \in H$,

$$\mu_{a_t\xi} \Longrightarrow \mu_\xi * \mu_{a\Omega} \qquad (t \to +\infty) \tag{4}$$

against all bounded continuous functions on $\mathbb{R}$.

Fix $s \in \mathbb{R}$ and put $C_s = a^* \alpha_s(a)$. For $t \ge \max(0, -s)$, (1) implies $\alpha_t(C_s) = a_t^* a_{t+s} \in M$. Hence for any $d, e \in M'$,

$$\langle d\Omega, \alpha_t(C_s) e\Omega \rangle = \langle d\Omega, e\,\alpha_t(C_s)\Omega \rangle = \langle e^* d\Omega, U(t) C_s \Omega \rangle \longrightarrow \langle e^* d\Omega, \Omega \rangle \langle \Omega, C_s \Omega \rangle = \langle d\Omega, e\Omega \rangle \langle \Omega, C_s \Omega \rangle$$

as $t \to +\infty$, using (3) and $U(t)\Omega = \Omega$. Since $M'\Omega$ is dense and $\|\alpha_t(C_s)\| \le \|a\|^2$, it follows that $\alpha_t(C_s) \to \langle \Omega, C_s \Omega \rangle 1$ in the weak operator topology. Therefore, for every $\xi \in H$ and $s \in \mathbb{R}$,

$$\int e^{isq}\, d\mu_{a_t\xi}(q) = \langle a_t\xi, U(s) a_t\xi \rangle = \langle \xi, \alpha_t(C_s) U(s)\xi \rangle \longrightarrow \langle \xi, U(s)\xi \rangle \langle a\Omega, U(s) a\Omega \rangle,$$

which is the Fourier transform of $\mu_\xi * \mu_{a\Omega}$. Because the total masses are uniformly bounded by $\|a\|^2\|\xi\|^2$, Fourier inversion and dominated convergence give convergence against $C_c^\infty(\mathbb{R})$, and uniform approximation extends this to $C_c(\mathbb{R})$. Evaluating at $s = 0$ gives convergence of total masses $\mu_{a_t\xi}(\mathbb{R}) \to (\mu_\xi * \mu_{a\Omega})(\mathbb{R})$; pairing with a continuous compactly supported cutoff equal to $1$ on $[-R, R]$ bounds the tails uniformly and establishes (4) on $C_b(\mathbb{R})$.

---

## 2. Recovering All Late Translations

Write $E_j$ for the spectral measure of $Q_j$. Disintegrating $D(b) = S^*(1 \otimes b)S$ with respect to $E_A$ gives

$$D(b) = \int E_A(dq) \otimes \alpha_{-xq}^B(b). \tag{5}$$

Fix $b \in N$. For $a \in M$ and $t \ge 0$, we have $a_t \in M$ by (1), so

$$X_t = (a_t^* \otimes 1) D(b) (a_t \otimes 1) \in \mathcal{R}.$$

For any $\eta, \zeta \in H_B$, strong continuity of $U_B$ implies that $f(q) = \langle \eta, \alpha_{-xq}^B(b)\zeta \rangle$ belongs to $C_b(\mathbb{R})$. By (4) and (5), for every $\xi \in H_A$,

$$\langle \xi \otimes \eta, X_t(\xi \otimes \zeta) \rangle = \int f(q)\, d\mu_{a_t\xi}(q) \longrightarrow \iint f(q+r)\, d\mu_\xi(q)\, d\mu_{a\Omega_A}(r). \tag{6}$$

Define the bounded operator $b_a \in B(H_B)$ weakly by

$$b_a = \int \alpha_{-xr}^B(b)\, d\mu_{a\Omega_A}(r), \qquad \|b_a\| \le \|b\|\,\|a\Omega_A\|^2. \tag{7}$$

By (5), the translation group law $\alpha_{-x(q+r)}^B = \alpha_{-xq}^B \circ \alpha_{-xr}^B$, and Fubini's theorem, the right-hand side of (6) equals $\langle \xi \otimes \eta, D(b_a)(\xi \otimes \zeta) \rangle$. Complex polarization in $\xi$ extends this to all elementary tensors, and the uniform bound $\|X_t\| \le \|a\|^2\|b\|$ extends convergence to the full Hilbert space $H_A \otimes H_B$. Weak closure of $\mathcal{R}$ therefore yields $D(b_a) \in \mathcal{R}$ for every $a \in M$ and $b \in N$.

Now fix $c \ge 0$. Because $\sigma(Q_A) = [0, \infty)$, for each integer $n \ge 1$ we may choose a unit vector $v_n$ in the spectral subspace of $Q_A$ for $(c - 1/n, c + 1/n)$. By cyclicity of $\Omega_A$ for $M$, choose $a_n \in M$ with $\|a_n\Omega_A - v_n\| < 1/n$. For any $g \in C_b(\mathbb{R})$,

$$\left|\int g\, d\mu_{a_n\Omega_A} - \int g\, d\mu_{v_n}\right| \le \|g\|_\infty \big(\|a_n\Omega_A\| + \|v_n\|\big)\|a_n\Omega_A - v_n\| \le \|g\|_\infty \frac{2 + 1/n}{n},$$

so $\mu_{a_n\Omega_A} \Rightarrow \delta_c$ weakly. Consequently, by (7), $b_{a_n} \to \alpha_{-xc}^B(b)$ in the weak operator topology with uniformly bounded norms $\|b_{a_n}\| \le \|b\|(1 + 1/n)^2$. Since tensoring with $1$ and conjugating by the fixed unitary $S$ preserve bounded weak-operator convergence, weak closure of $\mathcal{R}$ gives

$$D(\alpha_{-xc}^B(b)) \in \mathcal{R} \qquad (c \ge 0,\; b \in N). \tag{8}$$

The two limits are taken sequentially: $t \to +\infty$ for each fixed $a_n$ first, then $n \to \infty$, so any growth of $\|a_n\|$ is harmless. Because $x < 0$, $-xc$ sweeps $[0, \infty)$, supplying all nonnegative translations of $N$, while (1) already supplies all nonpositive translations.

---

## 3. Full-Line Irreducibility

For either copy, let $F$ denote the half-line algebra ($M$ or $N$) and set $L = \big(\bigcup_{t \in \mathbb{R}} \alpha_t(F)\big)''$. We prove $L = B(H)$. If $T \in L'$ and $b \in F$, then $U(t)\Omega = \Omega$ and $[T, \alpha_t(b)] = 0$ give

$$\langle T^*\Omega, U(t)b\Omega \rangle = \langle \Omega, T \alpha_t(b)\Omega \rangle = \langle \Omega, \alpha_t(b) T\Omega \rangle = \langle b^*\Omega, U(-t) T\Omega \rangle$$

for all $t \in \mathbb{R}$. Because $Q \ge 0$, the left-hand side is the Fourier transform of a finite complex Borel measure supported in $[0, \infty)$, whereas the right-hand side is the Fourier transform of a finite complex Borel measure supported in $(-\infty, 0]$. By uniqueness of Fourier transforms, the common measure is supported at $\{0\}$. Since $E(\{0\}) = |\Omega\rangle\langle\Omega|$, evaluating at $t = 0$ gives

$$\langle T^*\Omega, b\Omega \rangle = \langle T^*\Omega, \Omega \rangle \langle \Omega, b\Omega \rangle \qquad (b \in F).$$

Cyclicity of $\Omega$ for $F$ forces $T^*\Omega = \langle \Omega, T^*\Omega \rangle \Omega$. Since $T^* \in F'$ and $F\Omega$ is dense, $T^* = \langle \Omega, T^*\Omega \rangle 1$. Hence $L' = \mathbb{C} 1$ and $L = B(H)$.

---

## 4. Removing the Remaining Dressing

Set $\mathcal{L} = S \mathcal{R} S^*$. By (8), (1), and Section 3 applied to $N$, we obtain $1 \otimes B(H_B) \subseteq \mathcal{L}$. Moreover, $\mathcal{L}$ contains

$$S(a \otimes 1)S^* = \int \alpha_{xq}^A(a) \otimes E_B(dq) \qquad (a \in M).$$

Every $T \in \mathcal{L}'$ commutes with $1 \otimes B(H_B)$ and hence has the form $T = Y \otimes 1$ for some $Y \in B(H_A)$. Taking the expectation in any unit vector $w \in H_B$ of the commutator $[Y \otimes 1, S(a \otimes 1)S^*] = 0$ gives

$$\left[Y,\; \int \alpha_{xq}^A(a)\, d\mu_w(q)\right] = 0 \qquad (a \in M).$$

For every $c \ge 0$, choose unit vectors $w_n$ in the spectral subspaces of $Q_B$ for $(c - 1/n, c + 1/n)$. Strong continuity of $U_A$ gives weak-operator convergence of $\int \alpha_{xq}^A(a)\, d\mu_{w_n}(q)$ to $\alpha_{xc}^A(a)$, so $[Y, \alpha_{xc}^A(a)] = 0$ for all $c \ge 0$ and $a \in M$. In particular, for $c = 0$ (taking $w = \Omega_B$) we have $[Y, a] = 0$ for all $a \in M$, and hence by (1) $[Y, \alpha_t^A(a)] = 0$ for all $t \ge 0$. Since $x < 0$, $\{xc : c \ge 0\} = (-\infty, 0]$, so $Y$ commutes with $\alpha_t^A(M)$ for all $t \in \mathbb{R}$. Section 3 applied to $M$ gives $Y \in \mathbb{C} 1$. Therefore $\mathcal{L}' = \mathbb{C} 1$, and unitary equivalence together with the bicommutant theorem yields

$$\mathcal{A}_x' = \mathbb{C} 1, \qquad \mathcal{A}_x = B(H_A \otimes H_B).$$

---

## 5. Independent Cesàro-Average Strengthening and Boundary Checks

The conclusion holds under strictly weaker spectral assumptions—without absolute continuity of $Q_j$, half-line duality, or a stress tensor.

**Theorem (General Positive-Energy Vacuum Model).** Let $M \subseteq B(H_A)$ and $N \subseteq B(H_B)$ be von Neumann algebras on Hilbert spaces of dimension $> 1$. Let $Q_j \ge 0$ be self-adjoint on $H_j$ with $\ker Q_j = \mathbb{C}\Omega_j$ for cyclic separating unit vectors $\Omega_A \in H_A$ and $\Omega_B \in H_B$, and suppose $\alpha_t^A(M) \subseteq M$ ($t \ge 0$) and $\alpha_t^B(N) \subseteq N$ ($t \le 0$). Then for every finite $x < 0$, $\mathcal{A}_x = B(H_A \otimes H_B)$.

*Proof.*
1. **Unboundedness of $\sigma(Q_j)$:** Suppose $Q$ were bounded on a copy with half-line algebra $F$ and $\dim H > 1$. For any $f \in F$ and $g \in F'$, the function $z \mapsto [e^{izQ} f e^{-izQ}, g]$ is entire and vanishes on the inward half-line ($\pm t \ge 0$), hence vanishes for all $t \in \mathbb{R}$. Thus $F$ contains all its translates, so Section 3 gives $F = B(H)$. This contradicts separation of $\Omega$, because the orthogonal projection onto $\Omega^\perp$ is nonzero and annihilates $\Omega$. Therefore $\sigma(Q_A)$ and $\sigma(Q_B)$ are unbounded above.
2. **Mean ergodic convolution limit:** Replace (3) by the mean ergodic theorem: for any self-adjoint $Q \ge 0$ with $\ker Q = \mathbb{C}\Omega$,
   $$\frac{1}{L} \int_0^L U(s)\, ds \longrightarrow |\Omega\rangle\langle\Omega| \quad \text{strongly as } L \to +\infty.$$
   For fixed $t \in \mathbb{R}$ and $C = a^* \alpha_t(a)$, the bounded initial interval $0 \le s < \max(0, -t)$ has weight $O(1/L)$, so for $h, k \in M'$,
   $$\frac{1}{L} \int_0^L \langle h\Omega, \alpha_s(C) k\Omega \rangle\, ds \longrightarrow \langle h\Omega, k\Omega \rangle \langle \Omega, C\Omega \rangle.$$
   Density of $M'\Omega$ and uniform boundedness give weak convergence of $\frac{1}{L}\int_0^L \mu_{a_s\xi}\, ds \Rightarrow \mu_\xi * \mu_{a\Omega_A}$ by Lévy's continuity theorem (or directly if the limit mass is $0$).
3. **Cesàro weak integrals in $\mathcal{R}$:** For $b \in N$, the Riemann-sum weak integral $\frac{1}{L}\int_0^L (a_s^* \otimes 1) D(b) (a_s \otimes 1)\, ds$ belongs to $\mathcal{R}$ and converges weakly to $D(b_a)$ with $b_a$ as in (7). Approximating unit vectors in shrinking spectral windows around any $c \in \sigma(Q_A)$ by $a_n\Omega_A$ gives $D(\alpha_{-xc}^B(N)) \subseteq \mathcal{R}$ for all $c \in \sigma(Q_A)$. For any $u \in \mathbb{R}$, unboundedness of $\sigma(Q_A)$ provides $c \in \sigma(Q_A)$ with $-xc \ge u$; then $\alpha_{u + xc}^B(N) \subseteq N$ by (1), yielding $D(\alpha_u^B(N)) \subseteq \mathcal{R}$ for all $u \in \mathbb{R}$.
4. **Conclusion:** Section 3 gives $1 \otimes B(H_B) \subseteq S \mathcal{R} S^*$, and repeating the spectral-window argument on $Q_B$ with unbounded $\sigma(Q_B)$ and inward inclusion $\alpha_u^A(M) \subseteq \alpha_{xc}^A(M)$ (choosing $c \in \sigma(Q_B)$ with $u - xc \ge 0$) gives $Y \in \mathbb{C} 1$. $\square$

### Boundary Checks

- **Sign of $x$ ($x \ge 0$):** If $x \ge 0$, then $S(M \otimes 1)S^* \subseteq M \mathbin{\bar\otimes} B(H_B)$ by (1), so $M' \otimes 1 \subseteq \mathcal{L}'$, yielding a nontrivial commutant whenever $\dim H_A > 1$. The outward translation in (8) depends essentially on $x < 0$.
- **Necessity of unique vacuum ($\dim \ker Q_j = 1$):** Replace each copy by $H \otimes \mathbb{C}^2$, $F \mathbin{\bar\otimes} D_2$ ($D_2$ the diagonal $2 \times 2$ algebra), $Q \otimes 1$, and $\Omega \otimes (1, 1)/\sqrt{2}$. Half-line cyclicity, separation, and translation inclusions remain valid, while $\dim \ker(Q \otimes 1) = 2$; the diagonal rank-one projections in the auxiliary factors commute with all dressed generators, giving a nonscalar commutant.
- **Scope:** This result resolves the finite-$x < 0$ matter algebra with a classical clock in the two-copy chiral vacuum model of [1]; the infinite-shock free-product limit, a quantized observer clock, and four-dimensional extensions lie outside its scope.

---

## References

1. Wentao Cui and David K. Kolchmeyer, *A de Sitter Anti-Scrambling Algebra*, arXiv:2607.13665 (2026), https://arxiv.org/abs/2607.13665 (§§2.2.1–2.2.2, §3.2.1, §4.1 Conjecture 1).
2. Beatrix Mühlmann, *Notes on de Sitter Space*, arXiv:2609.19454 (2026), https://arxiv.org/abs/2609.19454 (§8.5).
