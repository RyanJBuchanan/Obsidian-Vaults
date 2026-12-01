$$
F_{n,k} \;=\; (-1)^{\binom{n}{k}}.
$$

Assume $k$ is proportional to $n$; write $n = a k$ for some fixed real \(a>0\). Then

$$
F_{n,k} = (-1)^{\binom{a k}{k}}
= (-1)^{\dfrac{(a k)!}{k!\,((a-1)k)!}}.
$$

Equivalently, since for any integer \(m\) we have $(-1)^m$ = $e^{i\pi m}$,

$$
F_{n,k} \;=\; e^{\,i\pi \binom{a k}{k}}.
$$

---

### Exact algebra for \(a=2\)

When $a=2$ so $n=2k$ the binomial coefficient simplifies to the familiar central binomial coefficient:

$$
\binom{2k}{k} = \frac{(2k)!}{(k!)^2}
= \frac{(k+1)(k+2)\cdots(2k)}{1\cdot 2\cdots k}
= \prod_{x=1}^k \frac{k+x}{x}.
$$

So

$$
F_{n,k} \;=\; (-1)^{\prod_{x=1}^k \frac{k+x}{x}} \;=\; e^{\,i\pi \binom{2k}{k}}.
$$

**Important correction:** the product representation above is exact, but it is **not** valid to rewrite that product as a simple power-plus-sum like
$\big(\tfrac{n}{2x}\big)^{n/2} + \sum_{x=1}^{n/2}\tfrac{n}{4x}$.  
That step is algebraically incorrect. The product does **not** collapse to such a sum/power expression without additional approximations.

---

### Asymptotic (Stirling) approximation of \(\displaystyle \binom{a k}{k}\)

Use Stirling’s approximation $$m! \sim \sqrt{2\pi m}\,(m/e)^m$$. Compute the logarithm:

$$
\begin{aligned}
\log \binom{a k}{k}
&\approx \big(a k\big)\log(a k) - a k + \tfrac{1}{2}\log(2\pi a k) \\
&\qquad -\big(k\log k - k + \tfrac{1}{2}\log(2\pi k)\big) \\
&\qquad -\big((a-1)k\log((a-1)k) - (a-1)k + \tfrac{1}{2}\log(2\pi (a-1)k)\big).
\end{aligned}
$$

The linear $\pm k$ terms cancel, so simplifying gives

$$
\log\binom{a k}{k}
\;\approx\; k\Big(a\log a - (a-1)\log(a-1)\Big)
\;+\; \tfrac{1}{2}\Big(\log a - \log(a-1) - \log(2\pi k)\Big).
$$

Exponentiating yields the standard leading asymptotic

$$
\boxed{ \quad
\binom{a k}{k}
\sim
\frac{1}{\sqrt{2\pi k}}\,\sqrt{\frac{a}{\,a-1\,}}\,
\exp\!\Big( k\big[a\log a - (a-1)\log(a-1)\big]\Big).
\quad }
$$

Valid for fixed $a>1$ as $k\to\infty$ 

---

### Special case \(a=2\) (explicit and well-known)

Set $a=2$. Then $a\log a - (a-1)\log(a-1) = 2\log 2$. The prefactor $sqrt{a/(a-1)} / \sqrt{2\pi k} = 1/\sqrt{\pi k}\$ Hence

$$
\boxed{ \quad
\binom{2k}{k} \sim \frac{4^k}{\sqrt{\pi k}} \quad (k\to\infty).
\quad }
$$

Therefore, using $F_{n,k}=e^{i\pi \binom{2k}{k}}$. a Stirling-based approximation is

$$
F_{n,k} \approx \exp\!\Big(i\pi \cdot \frac{4^k}{\sqrt{\pi k}}\Big),
$$

understanding that the right-hand side is an approximation to the integer exponent $\binom{2k}{k}$.

---

### Parity remark (exact value of the sign when it matters)

Stirling gives a *real-number* approximation for the integer \(\binom{a k}{k}\).  
If you need the **exact** value of \( (-1)^{\binom{a k}{k}}\) (i.e. whether it equals \(+1\) or \(-1\)), you must determine the parity of the integer \(\binom{a k}{k}\) (its value mod \(2\)).  
Lucas’s theorem (binary-digit criterion) gives a clean test:

- For integers \(n,k\), $\binom{n}{k}$$ is odd **iff** every binary digit of \(k\) is ≤ the corresponding binary digit of \(n\).  
  Equivalently, $\binom{n}{k}$ is odd iff $k \& (n-k) = 0$  (bitwise AND equals zero).

Apply that to $n=2k$. Then $n-k=k$. so the condition becomes $k \& k = 0$, which holds only for \(k=0\).  
Thus for every integer \(k>0\),

$$
\binom{2k}{k} \text{ is even},\qquad\text{so}\qquad (-1)^{\binom{2k}{k}} = +1 \quad (k\ge 1).
$$

So the sign is exactly \(+1\) for all \(k\ge1\) when \(a=2\).  
(This is an exact combinatorial fact — no approximation needed.)

For general \(a\), use Lucas’s criterion on \(\binom{a k}{k}\) to decide parity exactly.

---

### Final cleaned-up summary

$$
\boxed{ \;
F_{n,k} = (-1)^{\binom{a k}{k}} = e^{\,i\pi \binom{a k}{k}},
\; \qquad n=a k.
\;}
$$

With Stirling’s approximation

$$
\binom{a k}{k}
\sim
\frac{1}{\sqrt{2\pi k}}\,\sqrt{\frac{a}{a-1}}\,
\exp\!\Big( k\big[a\log a - (a-1)\log(a-1)\big]\Big).
$$

Special cases:
- \(a=1\): \(\binom{k}{k}=1\) so \(F_{n,k}=(-1)^1=-1=e^{i\pi}\).
- \(a=2\): \(\binom{2k}{k}\) is even for all \(k\ge1\), so \(F_{n,k}=1\) exactly; asymptotically \(\binom{2k}{k}\sim 4^k/\sqrt{\pi k}\).
