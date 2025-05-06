---
date: 2025-04-28T18:07
Status: 
tags: []
---
**Etiquetas**: [[Sistemas de Ecuaciones Lineales (SEL) 1]]

# Definición de sistema de ecuaciones lineales

Es un sistema de $m$ ecuaciones lineales con $n$ incógnitas o variables $x_{1}, x_{2}, …, x_{n}$ es un conjunto finito de la forma:
(Esta es conocida como la Forma General o Estándar)
$$\begin{bmatrix} a_{11} x_{1}+ a_{12} x_{2}+ … +a_{1n} x_{n} = b_{1} \\ a_{21} x_{1}+ a_{22} x_{2}+ … +a_{2n} x_{n} = b_{2}\\ a_{31} x_{1}+ a_{32} x_{2}+ … +a_{3n} x_{n} = b_{3}\\ ....................................\\ ....................................\\ a_{m1} x_{1}+ a_{m2} x_{2}+ … +a_{mn} x_{n} = b_{m}\\ \end{bmatrix}$$

- $a_{ij}$ : Son los coeficientes reales del sistema (“i” indica la ecuación a la que pertenece y “j” la incógnita a la que acompaña).
- $x_{j}$ : Representa a las variables o incógnitas reales.
- $b_{i}$ son los términos independientes reales del sistema, con $i = 1, 2, …, m$ y $j = 1, 2, …, n$ .

La expresión matricial del SEL es

$$\begin{bmatrix} a_{11} & a_{12} & . & . & a_{1n} \\ a_{21} & a_{22} & . & . & a_{2n} \\ . & . & . & . & . \\ . & . & . & . & . \\ a_{m1} & a_{m2} & . & . & a_{mn} \\ \end{bmatrix}.\begin{bmatrix} x_{1} \\ x_{2} \\ . \\ . \\ x_{n}\end{bmatrix}=\begin{bmatrix} b_{1} \\ b_{2} \\ . \\ . \\ b_{n}\end{bmatrix}$$

O bien, en forma abreviada se escribe

$$A.X=B$$ 
 - $A$ de $mxn$ es la **matriz de coeficientes** 
- $X$ de $nx1$ es la **matriz de incógnitas** 
- $B$ de $mx1$ es la **matriz de los términos independientes** 