Historically, many string researchers have only considered two types of topologies for a string: open and closed. However, the story is much richer: a special type of string topology, known as the $SU(3)$ [[Junction|string junction]] appears in the Lund string model, which is visually represented in the shape of the letter Y, with each edge of the letter representing a single quark with a color charge.

### Minimal junction model (graph + groupoid intuition)

Model the web locally as a graph $G=(V,E)$. Each edge $e$ has tension $T_e>0$ and at a vertex $v$ the unit tangent pointing away is $\hat t_{e,v}$. Static balance at $v$ is
$$
\sum_{e\in E_v} T_e\,\hat t_{e,v} = 0.
$$

**T → Y symmetric example.** Two identical horizontal arms with tension $T_h$  and one vertical arm with tension $T_v$. Let the angle from vertical to one horizontal arm be $\theta$. Then
$$
2 T_h \sin\theta = T_v,
\qquad\text{so}\qquad
\sin\theta = \frac{T_v}{2T_h}.
$$

**Simple uncertainty model (linearized).** If $T_v\sim\mathcal N(\mu_v,\sigma_v^2)$  and $T_h\sim\mathcal N(\mu_h,\sigma_h^2)$ then for $\Theta = \arcsin(T_v/2T_h)$ we approximate
$$
\operatorname{Var}(\Theta) \approx \nabla f^\top \Sigma \,\nabla f,
$$
where $f(T_v,T_h)=\arcsin\!\big(T_v/(2T_h)\big)$ and $\Sigma=\mathrm{diag}(\sigma_v^2,\sigma_h^2)$ .
