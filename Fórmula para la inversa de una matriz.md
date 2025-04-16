---
date: 2025-04-15T21:52
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Fórmula para la inversa de una matriz

Propiedad: Si $A = (a_{ij})$ es una matriz $nxn$, entonces $A . Adj(A) = det(A) . I$

Teorema: Si $A$ es una matriz inversible, entonces $A^{-1} = \frac{1}{det(A)} . Adj(A)$

$\color{red}Demostracion$

Por la propiedad anterior: $A . Adj(A) = det(A) . I$
Premultiplicando ambos miembros por $A^{-1} : A^{-1} ( A . Adj(A)) = A^{-1} (det(A) . I)$
Asociando, y dividiendo por $det(A) ≠ 0$, se tiene: $A^{-1} = \frac{1}{det(A)} . Adj(A)$

$Ejemplo$:

$A = \begin{bmatrix} 3 & 2 & -1 \\  1 & 6 & 3 \\  2 & -4 & 0 \end{bmatrix}$, calcular $A^{-1}$ utilizando determinantes.

Usamos la formula $A^{-1} = \frac{1}{det(A)} . Adj(A)$


$A^{-1} = \frac{1}{det(A)} . Adj(A)= \frac{1}{64} . \begin{bmatrix} 12 & 4 & 12 \\  6 & 2 & -10 \\  -16 & 16 & 16 \end{bmatrix} = \begin{bmatrix} \frac{3}{16} & \frac{1}{16} & \frac{3}{16} \\  \frac{3}{32} & \frac{1}{32} & -\frac{5}{32} \\  -\frac{1}{4} & \frac{1}{4} & \frac{1}{4} \end{bmatrix}$





---
#### Vease también o relacionado

#### Referencias