---
date: 2025-06-19T19:11
Status: 
tags: []
---
**Etiquetas**: [[EigenVectores o Valores Propios]]

# Invertibilidad en Valores Propios

## Teorema: Invertibilidad ⇔ λ = 0 no es Eigenvalor  
$$
\boxed{A \text{ invertible} \iff \textcolor{red}{0 \text{ no es eigenvalor de } A}}
$$

### Demostración 
El polinomio característico de $A$ es:  
$$
p(\lambda) = \det(\lambda I - A) = \lambda^n + c_{n-1}\lambda^{n-1} + \cdots + c_1\lambda + \textcolor{blue}{c_0}
$$

Evaluamos en $\lambda = 0$:  
$$
p(0) = \det(-A) = (-1)^n \det(A) = \textcolor{blue}{c_0}
$$

Ahora conectamos los conceptos:

1. $\lambda = 0$ es eigenvalor $\iff p(0) = 0 \iff \textcolor{blue}{c_0} = 0$
2. $\textcolor{blue}{c_0} = (-1)^n \det(A)$, entonces:  
   $$
   c_0 = 0 \iff \det(A) = 0
   $$
3. Por el teorema fundamental de invertibilidad:  
   $$
   \det(A) = 0 \iff A \text{ no es invertible}
   $$

$$
\therefore \text{\textcolor{red}{A invertible}} \iff \det(A) \neq 0 \iff c_0 \neq 0 \iff \textcolor{red}{\lambda=0 \text{ no es eigenvalor}} \quad 
$$

### Ejemplo Concreto

Para $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$:  
- Eigenvalores: $\lambda_1 = 3,\ \lambda_2 = 1$ (ambos $\neq 0$)  
- $\det(A) = 3 \neq 0$ → $\textcolor{green}{\text{Invertible}}$

Para $B = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$:  
- Eigenvalores: $\lambda_1 = 5,\ \lambda_2 = 0$ → $\textcolor{red}{\text{No invertible}}$

## Ampliación del Teorema de versión creciente

### Añadidos:

Para $A$ matriz $n \times n$, son equivalentes:  
a) $A$ invertible  
b) $A\mathbf{x}=\mathbf{0}$ tiene solución única trivial  
... *(todas las condiciones anteriores)* ...  
t) $A^TA$ invertible  $$
\boxed{
\textcolor{purple}{\text{u) } \lambda = 0 \text{ no es eigenvalor de } A}
}
$$
### Interpretación Geométrica 

1. $\textcolor{red}{A \text{ no invertible}}$: Existe dirección donde $A$ **anula** vectores:  
   $$
   A\mathbf{v} = 0\cdot\mathbf{v} = \mathbf{0}
   $$
   El espacio se $\textcolor{red}{\text{colapsa}}$ en esa dirección (núcleo no trivial)

2. $\textcolor{green}{A \text{ invertible}}$: Preserva **todas** direcciones:  
   $$
   A\mathbf{v} = \lambda\mathbf{v} \text{ con } \lambda \neq 0
   $$
   Transformación $\textcolor{green}{\text{biyectiva}}$ (sin compresión a cero)
---
#### Vease también o relacionado

#### Referencias
- [[Howard Anton. Álgebra Lineal. 5ª Edición]] (7.1)