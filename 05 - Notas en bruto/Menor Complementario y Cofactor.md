---
date: 2025-04-15T19:33
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Menor Complementario

Sea $A = (a_{ij})$, una matriz de $nxn$

El menor o menor complementario de un elemento $a_{ij}$ se define como el determinante de la matriz que se obtiene de $A$ eliminando la fila $i$ y la columna $j$. Se simboliza $M_{ij}$.

$Ejemplo$:

Si $A = \begin{bmatrix} 3 & 2 & -1 \\  1 & 6 & 3 \\  2 & -4 & 0 \end{bmatrix}$, el menor correspondiente al elemento $a_{23} = 3$ (se suprime la F2 y C3). 

Entonces es  $M_{23} = \begin{bmatrix} 3 & 2 \\ 2 & -4 \end{bmatrix} = -12 - 4 = -16$ . (Observa que el menor es un determinante de un orden menor que el dado.)

# Cofactor

Sea $A = (a_{ij})$, una matriz de $nxn$

Se denomina cofactor del elemento $a_{ij}$ al número $(−1)^{i+j} . M_{ij}$ , se simboliza como $C_{ij}$
La expresión es: $C_{ij} = (−1)^{i+j} . M_{ij}$ .

Si $A = \begin{bmatrix} 3 & 2 & -1 \\  1 & 6 & 3 \\  2 & -4 & 0 \end{bmatrix}$, el cofactor correspondiente al elemento $a_{31} = 2$ es el numero 

$C_{31} = (−1)^{3+1} . M_{31} = \begin{bmatrix} 2 & -1 \\ 6 & 3 \end{bmatrix} = 6 - (-6) = 12$ . (Observar que si la suma $i+j = 3 + 1$ de la potencia de $(- 1)$ es par, el resultado es positivo y coincide con el menor $M_{31}$.) 


# Matriz Cofactor

Sea $A = (a_{ij})$, una matriz de $nxn$

Se llama matriz cofactor de A y, se anota, $Cofact(A)$. Es la matriz de elemento genérico $C_{ij}$.

$Cofact(A) = \begin{bmatrix} C_{11} & C_{12} & . & . & C_{1n}  \\  C_{21} & C_{22} & . & . & C_{2n} \\  . & . & . & . & . \\ . & . & . & . & . \\ C_{n1} & C_{n2} & . & . & C_{nn} \end{bmatrix}$

 
$Ejemplo$:

Sea $A = \begin{bmatrix} 3 & 2 & -1 \\  1 & 6 & 3 \\  2 & -4 & 0 \end{bmatrix}$, $Cofact(A) = (C_{ij}) = \begin{bmatrix} 12 & 6 & -16 \\  -4 & -2 & 12 \\ 12 & -10 & 16 \end{bmatrix}$ es la matriz cofactor de A.


(Este es un caso $3x3$ donde $ij$ pueden tomar $\text{1, 2 , 3 }$)


# Matriz Adjunta

Sea $A = (a_{ij})$, una matriz de $nxn$

Es la matriz transpuesta de la matriz cofactor de A. Se anota $Adj(A)$ .
La expresión es: $Adj(A) = (Cofact(A))^T$

Si $A = \begin{bmatrix} 3 & 2 & -1 \\  1 & 6 & 3 \\  2 & -4 & 0 \end{bmatrix}$

La matriz adjunta de A es:

$Adj(A) = (Cofact(A))^T = Cofact(A^T) = \begin{bmatrix} 12 & -4 & 12 \\  6 & -2 & -10 \\ -16 & -12 & 16 \end{bmatrix}$

(Se obtiene la misma matriz al transponer la matriz cofactor de A, que si se calcula la matriz cofactor de la transpuesta de A.)














---
#### Vease también o relacionado

#### Referencias