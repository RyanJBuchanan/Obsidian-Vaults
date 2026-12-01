
* Codomain of $\Psi$ and $\Phi$ is a common site $S$ (e.g. [[Causal Sets]], [[AQFT|spacetime open sets]], or graphs)
* [[Deformation Quantization]]:
$$\Gamma(\psi) \times \Gamma(\phi) \longrightarrow \mathbb{C} [[\kappa]]$$

Propagator:
$$(\mathcal{P}_{\kappa} \psi)(x) = \psi(x) + \kappa \sum_{x \sim y} \phi(y \sim x) \psi(y) $$
where $x \sim y$ is an adjacency relation.

On a #graph this just becomes:
$$\mathcal{P}_{\kappa} = I + \kappa A$$ with $\kappa$ the #coupling. #synchronization 

#topology #communication

### Example
[[Isotony]]: if the adjacency relationship is given by $V \sim U$ iff $V \subseteq U$, then we have
$$\mathcal{A}\bigg((\mathcal{P}_{\kappa}) (V) \bigg) \subseteq \mathcal{A}\bigg((\mathcal{P}_{\kappa}) (U) \bigg)$$
assuming there is some $W$ such that $V \subseteq U \subseteq W$. If we assume [[Spacetime|spacetime]] is infinitely extensible in the timelike direction, then we can always find such a $W$: the [[Light cones|lightcone]] $\mathbb{L}_\infty^{3+1}$, where the "+1" (timelike) direction is extended to infinity at both ends. 

