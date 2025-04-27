---
date: 2025-04-27T19:49
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Operaciones Elementales de Filas

Las siguientes son las operaciones elementales de filas que pueden realizarse sobre las filas de una matriz.

1) Intercambiar dos filas.
2) Multiplicar a una fila por un escalar no nulo.
3) Sumar a una fila un múltiplo de otra fila.

$Ejemplo$:

$\begin{bmatrix} 2 & 1 \\ 1 & 3 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & \frac{1}{2} \\ 1 & 3 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & \frac{1}{2} \\ 0 & -\frac{5}{2} \\ \end{bmatrix} \sim \begin{bmatrix} 1 & \frac{1}{2} \\ 0 & 1 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ \end{bmatrix}$
   
$\sim_{1} = \frac{1}{2}F_{1} \rightarrow F_{1}'$
$\sim_{2} = F_{1} + (-1)F_{2} \rightarrow F_{2}'$
$\sim_{3} = -\frac{2}{5}F_{2} \rightarrow F_{2}'$

(la ultima matriz es una escalonada reducida)


# Matriz Elemental

Se dice que una matriz de $nxn$ es una matriz elemental si es posible obtenerla a partir de la matriz $I$ mediante UNA SOLA operación elemental.

$E_{1} = \begin{bmatrix} 1 & 0 \\ 0 & 2 \\ \end{bmatrix}$ elemental

$I_{2} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & 0 \\ 0 & 2 \\ \end{bmatrix}$ = $E_{1}$

$\sim_{1} = 2F_{2} \rightarrow F_{}'$

$E_{2} = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ elemental

$I_{3} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \sim \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ = $E_{2}$

$\sim_{1} = F_{1} \leftrightarrow F_{2}$

$A = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 2 \end{bmatrix}$ No es elemental (Ya que necesitas dos operaciones para llegar a $I$)

$I_{3} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \sim \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \sim \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 2 \end{bmatrix}$ = $E_{2}$

$\sim_{1} = F_{1} \leftrightarrow F_{2}$
$\sim_{2} = 2F_{3} \rightarrow F_{3}'$

Propiedades:

1) La post multiplicación de una matriz elemental por una matriz cualquier A, da por resultado una matriz B que tiene la misma operación elemental de $\color{skyblue}columnas$ que la matriz elemental

$A.E = \begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{bmatrix} . \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix} = \begin{bmatrix} a_{12} & a_{11} & a_{13} \\ a_{22} & a_{21} & a_{23} \\ a_{32} & a_{31} & a_{33} \end{bmatrix}$

$C_{1} \leftrightarrow C_{2}$

2) La post multiplicación de una matriz elemental por una matriz cualquier A, da por resultado una matriz B que tiene la misma operación elemental de $\color{skyblue}filas$ que la matriz elemental

$A.E = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix} . \begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{bmatrix} = \begin{bmatrix} a_{21} & a_{22} & a_{23} \\ a_{11} & a_{12} & a_{13} \\ a_{31} & a_{32} & a_{33} \end{bmatrix}$

$F_{1} \leftrightarrow F_{2}$




---
#### Vease también o relacionado

#### Referencias