---
date: 2025-06-18T17:57
Status: 
tags: []
---
**Etiquetas**: [[EigenVectores o Valores Propios]]

# Definición de EigenVector o Valor Propio

## Definiciones
Para una matriz $A \in M_{n \times n}(\mathbb{R})$:

1. **Vector Propio**:  
   Un vector $\mathbf{x} \neq \mathbf{0}$ tal que:  
   $$\boxed{A\mathbf{x} = \lambda \mathbf{x}}$$  
   donde $\lambda \in \mathbb{R}$.

2. **Valor Propio**:  
   El escalar $\lambda$ asociado al vector propio $\mathbf{x}$.

*Interpretación geométrica*:  
$A$ transforma $\mathbf{x}$ en un múltiplo escalar de sí mismo (alarga/contrae sin cambiar dirección).

![[DefinicióndeEigenVectoroValor Propio.png]]
## Cálculo de Valores Propios
1. **Ecuación Característica**:  
   $$\det(\lambda I - A) = 0$$

2. **Polinomio Característico**:  
   $$p(\lambda) = \det(\lambda I - A) = \lambda^n + c_{n-1}\lambda^{n-1} + \dots + c_0$$

**Teorema**:  
- Una matriz $n \times n$ tiene a lo sumo $n$ valores propios distintos.
- Las raíces reales de $p(\lambda) = 0$ son los valores propios.

### Ejemplo (Matriz 3×3)
Para $A = \begin{bmatrix}0 & 1 & 0\\0 & 0 & 1\\4 & -17 & 8\end{bmatrix}$:

1. Polinomio característico:  
   $$\det\begin{bmatrix}\lambda & -1 & 0\\0 & \lambda & -1\\-4 & 17 & \lambda-8\end{bmatrix} = \lambda^3 - 8\lambda^2 + 17\lambda - 4 = 0$$

2. Búsqueda de raíces:  
   - Divisores de $-4$: $\pm1, \pm2, \pm4$.  
   - $\lambda=4$ es raíz:  
     $$(4)^3 - 8(4)^2 + 17(4) - 4 = 0$$

3. Factorización:  
   $$(\lambda - 4)(\lambda^2 - 4\lambda + 1) = 0$$  
   Soluciones:  
   $$\lambda = 4, \quad \lambda = 2 \pm \sqrt{3}$$

## Cálculo de Vectores Propios
Para cada $\lambda_i$, resolver:  
$$(A - \lambda_i I)\mathbf{x} = \mathbf{0}$$

**Ejemplo**: Para $\lambda = 4$ en la matriz anterior:  
$$\begin{bmatrix}-4 & 1 & 0\\0 & -4 & 1\\4 & -17 & 4\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix} = \mathbf{0}$$  
Solución: $\mathbf{x} = k(1, 4, 16)$, $k \neq 0$.

## Propiedades Clave
1. **Matriz Triangular**:  
   Los valores propios son los elementos diagonales.

2. **Matriz Invertible**:  
   $\lambda = 0$ no es valor propio si $A$ es invertible.

3. **Traza y Determinante**:  
   - $\sum \lambda_i = \text{tr}(A)$  
   - $\prod \lambda_i = \det(A)$
2. **Equivalencias (Teorema)**:  
   Para $A$ matriz $n \times n$ y $\lambda \in \mathbb{R}$, son equivalentes:
   - a) $\lambda$ es un valor propio de $A$
   - b) El sistema $(\lambda I - A)\mathbf{x} = \mathbf{0}$ tiene soluciones no triviales
   - c) Existe $\mathbf{x} \neq \mathbf{0}$ tal que $A\mathbf{x} = \lambda\mathbf{x}$
   - d) $\lambda$ es solución de $\det(\lambda I - A) = 0$

---
#### Vease también o relacionado

#### Referencias
[[Howard Anton. Álgebra Lineal. 5ª Edición]] (7.1)