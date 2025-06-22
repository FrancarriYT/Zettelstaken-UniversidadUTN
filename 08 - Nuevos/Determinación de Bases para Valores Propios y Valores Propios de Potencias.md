---
date: 2025-06-19T18:49
Status: 
tags: []
---
**Etiquetas**: [[EigenVectores o Valores Propios]]

# Determinación de Bases para Valores Propios y Valores Propios de Potencias

## Bases de Valores Propios
Para una matriz $A \in M_{n \times n}(\mathbb{R})$, el **eigenespacio** $E_\lambda$ correspondiente a un eigenvalor $\lambda$ es el espacio solución del sistema homogéneo:
$$\boxed{(\lambda I - A)\mathbf{x} = \mathbf{0}}$$

**Propiedades**:
- $E_\lambda$ es un subespacio vectorial de $\mathbb{R}^n$
- $\dim(E_\lambda)$ se denomina *multiplicidad geométrica* de $\lambda$
- $\dim(E_\lambda) \leq$ multiplicidad algebraica de $\lambda$
- Una base de $E_\lambda$ consiste en los eigenvectores LI correspondientes a $\lambda$

### Pasos para hallar bases
1. Resolver $\det(\lambda I - A) = 0$ para hallar eigenvalores
2. Para cada $\lambda_i$, resolver $(\lambda_i I - A)\mathbf{x} = \mathbf{0}$
3. Parametrizar soluciones no triviales
4. Extraer vectores LI de la solución general

## Ejemplo: Bases para eigenespacios
Considere $A = \begin{bmatrix} 0 & 0 & -2 \\ 1 & 2 & 1 \\ 1 & 0 & 3 \end{bmatrix}$.  
Polinomio característico: $\det(\lambda I - A) = (\lambda - 1)(\lambda - 2)^2 = 0$  
Eigenvalores: $\lambda_1 = 1$ (mult. 1), $\lambda_2 = 2$ (mult. 2)

### Eigenespacio para $\lambda_2 = 2$
Sistema: $(2I - A)\mathbf{x} = \begin{bmatrix} 2 & 0 & 2 \\ -1 & 0 & -1 \\ -1 & 0 & -1 \end{bmatrix}\mathbf{x} = \mathbf{0}$  
Forma escalonada: $\begin{bmatrix} 2 & 0 & 2 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$  
Solución: $x_1 = -s$, $x_2 = t$, $x_3 = s$  
$$\mathbf{x} = s\begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix} + t\begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}\quad (s,t \in \mathbb{R})$$

Base para $E_2$: $\left\{ \begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix}, \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} \right\}$  
$\dim(E_2) = 2$ (igual a mult. algebraica)


### Eigenespacio para $\lambda_1 = 1$
Sistema: $(I - A)\mathbf{x} = \begin{bmatrix} 1 & 0 & 2 \\ -1 & -1 & -1 \\ -1 & 0 & -2 \end{bmatrix}\mathbf{x} = \mathbf{0}$  
Forma escalonada: $\begin{bmatrix} 1 & 0 & 2 \\ 0 & -1 & 1 \\ 0 & 0 & 0 \end{bmatrix}$  
Solución: $x_1 = -2s$, $x_2 = s$, $x_3 = s$  
$$\mathbf{x} = s\begin{bmatrix} -2 \\ 1 \\ 1 \end{bmatrix}\quad (s \in \mathbb{R})$$


Base para $E_1$: $\left\{ \begin{bmatrix} -2 \\ 1 \\ 1 \end{bmatrix} \right\}$  
$\dim(E_1) = 1$ (igual a mult. algebraica)

## Eigenvalores de Potencias de Matrices
### Teorema (Eigenvalores de $A^k$)
Si $\lambda$ es eigenvalor de $A$ con eigenvector $\mathbf{x}$, entonces para $k \in \mathbb{Z}^+$:
$$\boxed{A^k \mathbf{x} = \lambda^k \mathbf{x}}$$
Es decir:
- $\lambda^k$ es eigenvalor de $A^k$
- $\mathbf{x}$ sigue siendo eigenvector asociado

**Demostración** (por inducción (INDUCCIÓNNNNN) ):  
1. **Base**: $k=1 \Rightarrow A\mathbf{x} = \lambda\mathbf{x}$ (definición)  
2. **Paso inductivo**: Suponemos válido para $k$:  
   $A^k \mathbf{x} = \lambda^k \mathbf{x}$  
   Multiplicamos por $A$:  
   $A(A^k \mathbf{x}) = A(\lambda^k \mathbf{x})$  
   $\Rightarrow A^{k+1}\mathbf{x} = \lambda^k (A\mathbf{x}) = \lambda^k (\lambda \mathbf{x}) = \lambda^{k+1} \mathbf{x}$ 

### Ejemplo 6: Aplicación del teorema
Para la matriz $A$ del Ejemplo 5 con eigenvalores $\lambda_1=1$, $\lambda_2=2$:  
$$A^7 \text{ tiene eigenvalores } \lambda_1^7 = 1^7 = 1, \quad \lambda_2^7 = 2^7 = 128$$

**Eigenvectores de $A^7$**:
- Para $\lambda=128$: Mismos que para $\lambda=2$ en $A$  
  $\textcolor{pink}{\left\{ \begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix}, \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} \right\}}$
- Para $\lambda=1$: Mismo que para $\lambda=1$ en $A$  
  $\textcolor{pink}{\left\{ \begin{bmatrix} -2 \\ 1 \\ 1 \end{bmatrix} \right\}}$

$$
\boxed{\textbf{Observación importante:} \text{ Los eigenespacios de } A^k \text{ son idénticos a los de } A \text{ para cada eigenvalor. Solo cambian los eigenvalores, que se elevan a la potencia } k.}
$$


---
#### Vease también o relacionado
#### Referencias
- [[Howard Anton. Álgebra Lineal. 5ª Edición]] (7.1)