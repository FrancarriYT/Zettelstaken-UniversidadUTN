---
date: 2025-06-19T19:34
Status: 
tags: []
---
**Etiquetas**: [[EigenVectores o Valores Propios]]

# Diagonalización de Matrices

## Planteamiento del problema  
Para $A\in M_{n\times n}(\mathbb{R})$ se plantea:

1. Existe una base de $\mathbb{R}^n$ compuesta por eigenvectores de $A$.  
2. Existe $P$ invertible tal que $P^{-1}AP$ sea diagonal.  

$$
\colorbox{yellow!20}{$
\boxed{\text{Ambos enunciados son \,\textcolor{red}{equivalentes}.}}
$}
$$

## Teorema fundamental de la diagonalización

$$
\colorbox{blue!10}{$
\boxed{%
  A\text{ es diagonalizable}
  \;\iff\;
  A\text{ tiene }n\text{ eigenvectores linealmente independientes.}
}
$}
$$

### Esquema de la demostración

**(⇒)** Si $P^{-1}AP=D$ es diagonal, cada columna $p_j$ de $P$ verifica  
$$
A\,p_j = d_{jj}\,p_j
\quad (j=1,\dots,n),
$$  
y la invertibilidad de $P$ garantiza que $\{p_1,\dots,p_n\}$ sea LI.

**(⇐)** Si $\{v_1,\dots,v_n\}$ son $n$ eigenvectores LI, definimos  
$$
P = [\,v_1\;\cdots\;v_n\,],
\quad
D = \mathrm{diag}(\lambda_1,\dots,\lambda_n),
$$  
luego $AP=PD$ y así $P^{-1}AP=D$.

## Ejemplo ilustrativo

Sea $$
A = \begin{pmatrix}
4 & -1 \\[6pt]
2 & 1
\end{pmatrix}.
$$  
- Eigenvalores: $\lambda_1=3,\;\lambda_2=2$.  
- Eigenvectores: $v_1=(1,1)^\mathsf{T},\;v_2=(1,2)^\mathsf{T}$.  
- Tomamos $$
P=\begin{pmatrix}1&1\\[4pt]1&2\end{pmatrix},
$$  
y comprobamos  
$$
P^{-1}AP
= \begin{pmatrix}3&0\\[4pt]0&2\end{pmatrix}
\;\;
$$

## Criterios prácticos de diagonalización

1. $A$ debe poseer $n$ eigenvalores contando multiplicidades algebraicas.  
2. Para cada eigenvalor $\lambda$, $\dim E_\lambda = multiplicidad \ algebraica$.  
3. Particularmente, si $A$ es simétrica real o si todos sus eigenvalores son distintos, entonces $A$ es diagonalizable.

**Contraejemplo**  
$$
B=\begin{pmatrix}1&1\\[4pt]0&1\end{pmatrix}
$$  
tiene único eigenvalor $\lambda=1$ (mult. 2) pero $\dim E_1=1<2$, luego $B$ **no** es diagonalizable.


## Aplicaciones

- **Potencias**:  
  $$
  A^k = P\,D^k\,P^{-1}.
  $$
- **Exponencial matricial**:  
  $$
  e^A = P\,e^D\,P^{-1},
  \quad
  e^D=\mathrm{diag}\bigl(e^{\lambda_1},\dots,e^{\lambda_n}\bigr).
  $$
- **Sistemas dinámicos** $\mathbf{x}'=A\mathbf{x}$:  
  $$
  \mathbf{x}(t) = P\,e^{D\,t}\,P^{-1}\,\mathbf{x}_0.
  $$

---
#### Vease también o relacionado

#### Referencias
- [[Howard Anton. Álgebra Lineal. 5ª Edición]] (7.2)