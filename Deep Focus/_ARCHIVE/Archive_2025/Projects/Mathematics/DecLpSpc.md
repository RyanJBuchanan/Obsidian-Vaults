#categorytheory 


Throughout, let $S^{n}$ denote the $n$–sphere equipped with a fixed CW structure (used only to
organize marked loci), and let $P$ denote a fixed decoration parameter space.

An object of $\mathbf{DecLpSpc}$ is a pair $(X,\mathfrak{D}_{X})$ consisting of:
	\begin{enumerate}
		 1. a based topological space $X$, and
		 2. a decoration functor$$
		\mathfrak{D}_{X} : \mathbf{Loop}_{X} \longrightarrow \mathbf{Set}$$
		assigning to each loop $L : S^{n} \to X$ a set $\mathfrak{D}_{X}(L)$ of
		admissible decorations.

We write
$$\widehat{L}X \;:=\; LX \times \mathfrak{D}_{X}(LX)$$


A morphism 
	$$(f,\varphi) : (X,\mathfrak{D}_{X}) \longrightarrow (Y,\mathfrak{D}_{Y})$$
in $\mathbf{DecLpSpc}$ consists of:
	1. a continuous map $f : X \to Y$, and
	2. a natural transformation (the \emph{decoration connector})
		$$\varphi :
		\mathfrak{D}_{X}
		\Longrightarrow
		f^{\ast}\mathfrak{D}_{Y},$$
		that is, for every loop $L : S^{n}\to X$ a function
		$$	\varphi_{L} :
		\mathfrak{D}_{X}(L) \longrightarrow \mathfrak{D}_{Y}(f\circ L).$$
		
The connector $\varphi$ prescribes how decorations flow along $f$; in physical practice
it may encode trivial relabelings, screening or renormalization transformations,
or the action of auxiliary symmetry data.

Given composable morphisms
$$(X,\mathfrak{D}_{X})
	\xrightarrow{(f,\varphi)}
	(Y,\mathfrak{D}_{Y})
	\xrightarrow{(g,\psi)}
	(Z,\mathfrak{D}_{Z}),$$
their composite is
	$$$$$$
	(g,\psi)\circ(f,\varphi)
	:= \bigl(g\circ f,\; \psi\circ(f^{\ast}\varphi)\bigr),$$
	i.e. the geometric part composes as usual, while the decoration connector is
	the composite
	$$\mathfrak{D}_{X}(L)
	\xrightarrow{\;\varphi_{L}\;}
	\mathfrak{D}_{Y}(f\circ L)
	\xrightarrow{\;\psi_{f\circ L}\;}
	\mathfrak{D}_{Z}(g\circ f\circ L).$$
	
The identity morphism on $(X,\mathfrak{D}_{X})$ is
	$(\mathrm{id}_{X},\mathrm{id}_{\mathfrak{D}_{X}})$.

The data above endows $\mathbf{DecLpSpc}$ with the structure of a category: composition is associative, and identity morphisms act as strict units.


The forgetful functor
	$$	U : \mathbf{DecLpSpc} \longrightarrow \mathbf{Top}, \qquad
	(X,\mathfrak{D}_{X}) \longmapsto X,$$

admits a natural decorated loop space construction via $X \mapsto \widehat{L}X$, as described above.  


For every family of functions $\widetilde{f}(\mathbf{g}_j)$, each morphism (as in \eqref{eq:morphism}) gives us another natural transformation $F: \widetilde{f}(\mathbf{g}_j) \Rightarrow \widetilde{h}(\mathbf{p}_k)$, taking us to the family of functions on the decorations. Thus, the decorations themselves are not the only boon of this theory, but in-fact the functions over them, along with the appropriate natural transformations are what we want to focus on.