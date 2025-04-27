---
date: 2025-04-27T19:44
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Matriz Escalonada

Es una matriz escalonada por filas si se cumple las siguientes condiciones: 

1) Si una fila consta completamente de ceros, esta misma se encontrara en la parte de abajo de la matriz 
2) En cada fila no nula, el primer elemento no nulo será igual 1 (principal o pivote) 
3) En cada fila no nula, el primer elemento no nulo se encontrara más a la derecha que el primer elemento no nulo de la fila anterior 

Ejemplos:
$$\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ \end{bmatrix} Escalonada$$
$$\begin{bmatrix} 1 & 1 & 0 & 2 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ \end{bmatrix} Escalonada$$
$$\begin{bmatrix} 3 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 2 \\ \end{bmatrix} \text{No Escalonada }$$
$$\begin{bmatrix} 2 & 0\\ 0 & 1 \\ 0&0 \\ \end{bmatrix} \text{No Escalonada }$$


# Matriz Escalonada-Reducida 

Una matriz es escalonada y reducida por filas si satisface que: 

1) Esta en forma escalonada por filas
2) Cada fila que tiene a un 1 principal tiene ceros en todos los otros lugares

Ejemplos: 
![[Rango de una Matriz (Ejemplo).png]] 

# Rango de una Matriz Escalonada o Escalonada Reducida 

Dada una matriz de orden nxm se llama rango de A al número de filas NO NULAS que tenga una matriz escalonada equivalente de A. Es decir el rango de una matriz es el número de pivotes que presenta la matriz A al escalonarla

Ejemplo:
$$A=\begin{bmatrix} 1 & 2 \\ 0 & 0 \\ \end{bmatrix} \mapsto p(A)=1$$
$$A=\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 2 \\ 0&0 &0 \\ \end{bmatrix} \mapsto p(A)=2$$
El rango de la matriz Identidad es equivalente al orden que esta misma tiene: 

$$I=\begin{bmatrix} 1 & 0&0 \\ 0& 1 & 0\\ 0&0 &1 \\ \end{bmatrix}\mapsto p(A)=3$$




---
#### Vease también o relacionado

#### Referencias
