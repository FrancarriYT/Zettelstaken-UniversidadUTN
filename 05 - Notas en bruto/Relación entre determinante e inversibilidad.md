---
date: 2025-04-15T19:00
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Relación entre determinante e inversibilidad

I) Demostración a derecha: $A_{nxn}$ es inversible $\color{red}\text{si y solo si}$ $det(A) ≠ 0$

$\color{red}Demostracion$

$A = \begin{bmatrix} 2 & 1 \\ 5 & 3 \\ \end{bmatrix}$ $det(A)=(2) . (3)−(5) . (1)= 6 − 5 = 1$

$$det(A)=1 ≠ 0$$
Entonces, la matriz es inversible

Si dos matrices son iguales, sus determinantes también lo son: 
$$det(A) . det(A^{-1}) =det(A . A^{-1}) = det(I)$$

## Corolario (de la demostración anterior):

Si $A_{nxn}$ es inversible entonces $det(A^{-1}) = \frac{1}{det(A)}$ .

$\color{red}Demostracion$

$A = \begin{bmatrix} 2 & 1 \\ 5 & 3 \\ \end{bmatrix}$

$(A^{-1}) = \frac{1}{det(A)} . \begin{bmatrix} d & -b \\ -c & a \\ \end{bmatrix}$

Donde $A = \begin{bmatrix} a & b \\ c & d \\ \end{bmatrix}$
Entonces:

$A^{-1} = \frac{1}{det(A)} . \begin{bmatrix} d & -b \\ -c & a \\ \end{bmatrix}$


$A^{-1} = \frac{1}{1} . \begin{bmatrix} 3 & -1 \\ -5 & 2 \\ \end{bmatrix}$ = $\begin{bmatrix} 3 & -1 \\ -5 & 2 \\ \end{bmatrix}$

$det(A^{-1}) = \frac{1}{det(A)}$ $\rightarrow$ 1 = 1

## Teorema de versión creciente (2° versión) :

Sea $A$ una matriz cuadrada $nxn$. Los siguientes enunciados son equivalentes: 
1) $A$ es inversible.
2) $A$ es equivalente por filas a la matriz identidad 𝐼𝑛. 
3) rango (A) = $n$ 
4) $det(A)$ ≠ 0





















---
#### Vease también o relacionado

#### Referencias