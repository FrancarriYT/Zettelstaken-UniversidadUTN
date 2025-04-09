---
date: 2025-04-09T15:37
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Producto Elemental

## Producto Elemental

Sea $A$ una matriz de orden n, es $\text{Producto Elemental de A}$ al producto de $n$ elementos de $A$ pertenecientes a filas y columnas diferentes. Básicamente, multiplicar un elemento por fila y por columna sin repetir ninguno. (Permutación de columnas para las filas 1 a 3).


$$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 9 & 5 \\ 0 & 0 & -1 \end{bmatrix}$$

| $Permutacion$ | $\text{ Producto Elemental }$ | $Valor$           |
| ------------- | ----------------------------- | ----------------- |
| $(1,2,3)$     | $a_{11} . a_{22} . a_{33}$    | 1 . 9 . (-1) = -9 |
| $(1,3,2)$     | $a_{11} . a_{23} . a_{32}$    | 1 . 5 . 0 = 0     |
| $(2,1,3)$     | $a_{12} . a_{21} . a_{33}$    | 0 . 0 . -1 = 0    |
| $(2,3,1)$     | $a_{12} . a_{23} . a_{31}$    | 0 . 5 . 0 = 0     |
| $(3,1,2)$     | $a_{13} . a_{21} . a_{32}$    | 0 . 0 . 0 = 0     |
| $(3,2,1)$     | $a_{13} . a_{22} . a_{31}$    | 0 . 9 . 0 = 0     |

## Producto Elemental con Signo

Es el $\text{Producto Elemental}$ multiplicado por $(+1)$, si la permutación asociada al índice de columna es par y, por $(-1)$ si la permutación es impar

$$\begin{bmatrix} 2 & -1 & 2 \\ 0 & 1 & 3 \\ -2 & 0 & 1 \end{bmatrix}$$


| $\text{P.E}$               | $\text{Permutacion Asociada}$ | $\text{Num. de Inversiones }$ | $Signo$ | $\text{P.E con Signo}$                             |
| -------------------------- | ----------------------------- | ----------------------------- | ------- | -------------------------------------------------- |
| $a_{11} . a_{22} . a_{33}$ | $123$                         | 0                             | +       | +$a_{11} . a_{22} . a_{33}$ = 2 . 1 . 1 = 2        |
| $a_{11} . a_{23} . a_{32}$ | $132$                         | 1                             | -       | - $a_{11} . a_{23} . a_{32}$ = -(2 . 3 . 0) = 0    |
| $a_{12} . a_{21} . a_{33}$ | $213$                         | 1                             | -       | - $a_{12} . a_{21} . a_{33}$ = − ((−1) . 0. 1) = 0 |
| $a_{12} . a_{23} . a_{31}$ | $231$                         | 2                             | +       | + $a_{12} . a_{23} . a_{31}$ = −1 . 3. −2 = 6      |
| $a_{13} . a_{21} . a_{32}$ | $312$                         | 2                             | +       | + $a_{13} . a_{21} . a_{32}$ = 2 . 0 . 0 = 0       |
| $a_{13} . a_{22} . a_{31}$ | $321$                         | 3                             | -       | - $a_{13} . a_{22} . a_{31}$ = −(2 . 1 . −2) = 4   |

Conceptos utilizados:
### Permutación de orden n

Una permutación del conjunto de naturales {1, 2, …, n} es un arreglo de estos n elementos sin repetir ninguno.

$Ejemplo$:
En el conjunto de los números naturales {1, 2} con $n$ = 2, sólo hay dos permutaciones posibles: $(1, 2)$ y $(2, 1)$. 
En el conjunto {1, 2, 3, 4, 5} con $n$ = 5, una permutación posible es $(1, 3, 2, 4, 5)$, otra permutación es $(5, 3, 2, 1, 4)$, otra es $(1, 2, 3, 4, 5)$ (denominada “orden natural”), etc.

### Numero de inversiones de una permutación

Es el número total de cambios que presenta una permutación respecto del orden natural.

$Ejemplo$:
Si en un conjunto de los números naturales {1, 2, 3} yo hago un cambio (permutación) y ahora es (1, 3, 2), hice una inversión pero si hago (3, 1, 2), hice dos inversiones. 

### Clasificación de la permutación 

Una permutación es par si el número total de inversiones es par; caso contrario, es impar.
Para el P.E con signo, si es par es + y si es impar es - .

$Ejemplo$:
La permutación $(1, 3, 2)$ que presenta 1 inversión, se clasifica como una permutación par.
Si fuera (3, 1, 2), presenta 2 inversiones, se clasifica como una permutación impar.






---
#### Vease también o relacionado

#### Referencias