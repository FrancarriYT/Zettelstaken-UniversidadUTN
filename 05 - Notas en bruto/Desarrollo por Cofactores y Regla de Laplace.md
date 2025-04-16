---
date: 2025-04-15T20:55
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Desarrollo por Cofactores

El determinante de una matriz $A_{nxn}$ se puede calcular multiplicando los elementos de cualquier fila (o columna) por sus cofactores y sumando los productos resultantes.

- Determinante de $A$ desarrollado por la fila $i$: 
  $det(A) = a_{i1} . C_{i1} + a_{i2} . C_{i2} + ⋯ + a_{in} . C_{in}$

- Determinante de $A$ desarrollado por la columna $j$: 
  $det(A) = a_{1j} . C_{1j} + a_{2j} . C_{2j} + ⋯ + a_{nj} . C_{nj}$

$Ejemplo$:

$A = \begin{bmatrix} 3 & 2 & -1 \\  1 & 6 & 3 \\  2 & -4 & 0 \end{bmatrix}$, elegimos la Fila 3 que tiene un cero para el desarrollo o expansión por 

cofactores, por este motivo: 

$det(A) = 2 . C_{31} + -4 . C_{32} + 0 . C_{33} = 2 . (−1)^{3+1} . M_{31} + (-4) . (−1)^{3+2} . M_{32} = 64$

(Siempre es recomendable elegir la Fila o Columna con mayor cantidad de ceros.)

# Teorema (Regla de Laplace)

Sea $A$ una matriz de $nxn$ de la forma:

$A = \begin{bmatrix} a_{11} & a_{12} & . & . & a_{1n}  \\  a_{21} & a_{22} & . & . & a_{2n} \\  . & . & . & . & . \\ . & . & . & . & . \\ a_{n1} & a_{n2} & . & . & a_{nn} \end{bmatrix}$


Entonces el determinante de A se puede calcular haciendo la suma de los productos de los elementos de una línea (fila i o columna j; i, j = 1, 2,…, n) por sus respectivos cofactores.

Simbólicamente:

a) $det(A) = a_{i1} . C_{i1} + a_{i2} . C_{i2} + ⋯ + a_{in} . C_{in} = \sum_{j=1}^{n} a_{ij} . C_{ij}$
(desarrollo a lo largo de la i-ésima fila de A)

b) $det(A) = a_{1j} . C_{1j} + a_{2j} . C_{2j} + ⋯ + a_{nj} . C_{nj} = \sum_{i=1}^{n} a_{ij} . C_{ij}$
(desarrollo a lo largo de la i-ésima columna de A)

$Ejemplo$:

$A = \begin{bmatrix} -1 & 2 & -2 & 0 & 3 \\  3 & -3 & 2 & 1 & -1 \\  1 & 4 & 0 & 3 & 1 \\ 1 & -4 & -3 & 0 & 0 \\ 0 & -1 & 2 & -2 & -4 \end{bmatrix}$

Resultados:






---
#### Vease también o relacionado

#### Referencias