---
date: 2025-03-18T17:27
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Operaciones con Matrices
## Suma de Matrices

Si $A = [a_{ij}]$ y $B = [b_{ij}]$ son dos matrices del mismo tamaño *mxn*, entonces la suma A+B es la matriz $C = [c_{ij}]$.
*IMPORTANTE*: No se pueden sumar matrices de $\neq$ tamaño.

$$C_{ij} = a_{ij} + b_{ij}$$ 
Ejemplo:

     $A = \begin{bmatrix} 2 & 0 & 3 \\ 1 & -1 & 0 \\ \end{bmatrix}$
    
	 $B = \begin{bmatrix} -1 & 2 & 0 \\ 0 & 1 & 5 \\ \end{bmatrix}$
 
     $A+B = \begin{bmatrix} 1 & 2 & 3 \\ 1 & 0 & 5 \\ \end{bmatrix}$


## Resta de Matrices

Se define prácticamente de la misma forma que la suma, cambiando los signos de adición (+) por los de sustracción (-).

$$A-B = A + (-B)$$
Ejemplo:

     $A = \begin{bmatrix} 1 & -2 \\ 5 & 4 \\ \end{bmatrix}$
    
	 $B = \begin{bmatrix} 3 & 1 \\ 2 & 0 \\ \end{bmatrix}$
 
     $A+B = \begin{bmatrix} -2 & -3 \\ 3 & 4 \\ \end{bmatrix}$

#### Propiedades

Sean $A$, $B$ y $C$ del mismo tamaño,
- $A + B = B + A$  (Conmutativa)
- $(A + B) + C = A + (B + C)$ (Asociativa)
- $A + O = O + A = A$ (Elemento Neutro)
- $A + (-A) = -A + A = O$ (Elemento Opuesto)


## Multiplicación de una matriz por un escalar

Sean $A = [a_{ij}]$ y $k$ un escalar $(k ∈ \mathbb{R})$, el producto $kA$ es la matriz $B = [b_{ij}]$ del mismo tamaño que $A$. Es multiplicar $k$ por cada elemento de $A$.
$$b_{ij} = k.a_{ij}$$

Ejemplo:

     $A = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 2 \\ -1 & 4 & 5 \end{bmatrix}$

      $B = 2A = \begin{bmatrix} 2 & 4 & 0 \\ 6 & 2 & 4 \\ -2 & 8 & 10 \end{bmatrix}$
 
#### Propiedades

Sean $A$ y $B$ matrices de orden *mxn*, $k$ y $s$ escalares
- $k. (A + B) = kA + kB$
- $(k + s). A = k.A + s.A$
- $(k.s) A = k.(s.A) = S(k.A)$
- $1A = A$


## Multiplicación entre matrices

Sea $A = [a_{ij}]$ de *mxp* y $B = [b_{ij}]$ de *pxn*, el producto de $A . B$ es la matriz $C = [c_{ij}]$ de *mxn*. Para obtener $C = [c_{ij}]$, se debe sumar los productos de los elementos de la fila $i$ de $A$ por los elementos de la columna $j$ de $B$.

Ejemplos:

1)

     $A = \begin{bmatrix} 2 & 3 & 4 \\ 1 & -1 & 0 \\ \end{bmatrix}_{2x3}$
     
     $B = \begin{bmatrix} 2 & 0 \\ 1 & -1 \\ 1 & 2 \end{bmatrix}_{3x2}$

    $C = \begin{bmatrix} 2.2 + 3.1 + 4.1 & 2.0 + 3. (-1) + 4.2 \\ 1.2 + (-1).1 + 0.1 & 1.0 + (-1).(-1) + 0.2 \\ \end{bmatrix}$
     
     $C = \begin{bmatrix} 11 & 5 \\ 1 & 4 \\ \end{bmatrix}_{2x2}$ 

2)

    $B.A = \begin{bmatrix} 2 & 0 \\ 1 & -1 \\ 1 & 2 \end{bmatrix}_{3x2} .   \begin{bmatrix} 2 & 3 & 4 \\ 1 & -1 & 0 \\ \end{bmatrix}_{2x3} = \begin{bmatrix} 4 & 6 & 8 \\ 1 & 4 & 4 \\ 4 & 1 & 4 \end{bmatrix}_{3x3}$

*IMPORTANTE*: $A.B \neq B.A$

#### Propiedades

Sean $A$, $B$ y $C$ matrices y $k$ un escalar
- $(A.B).C = A.(B.C)$ (Siempre que el tamaño lo permita)
- $A.(B+C) = A.B + A.C$
- $(B+C). A = B.A + C.A$
- $AI = IA$
- $A.O = O.A = O$
- $k.(A.B) = (k.A).B = A.(k.B)$ 


## Potencia de una matriz cuadrada

La potencia enésima de una matriz cuadrada A se anota como $A^n$ y se define como:
*IMPORTANTE*: Si NO es cuadrada, no se puede elevar.

     $\text{Si }n = 0 \Rightarrow A^0 = 1$
     $\text{Si }n = 1 \Rightarrow A^1 = A$
     $\text{Si }n \geq 2 \Rightarrow AAAA......A= A \text{ "n. veces"}$

#### Propiedades

Sea A cuadrada, $m$, $n ∈ \mathbb{N}$
- $A^n . A^m = A^{n+m}$
- $(A^n)^m = A^{n.m}$

---
#### Vease también o relacionado

#### Referencias