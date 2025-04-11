---
date: 2025-04-09T14:26
Status: 
tags: []
---
**Etiquetas**: [[Algebra y Geometría Analítica]]

# Determinante de una matriz (nxn)

## Definición (Incompleta)

Es una función que a cada matriz cuadrada $nxn$ le asigna como imagen un número real.
(La función determinante de A o determinante de A es la función que asigna a cada matriz cuadrada A un número igual a la suma de los productos elementales con signo de A.) (Posible respuesta)

$$f : R^{nxn} \rightarrow R \text{ dada por } f(a) = det(A)$$

## Determinante de una matriz nxn
(Para ver esto es necesario ver [[Producto Elemental]])

El determinante es una función que a cada matriz cuadrada $nxn$ le asigna como imagen un número real.
El determinante de una matriz cuadrada $A$ es el número real que se obtiene al sumar todos los productos elementales con signo de dicha matriz.

Se simboliza como det(𝐴) o |𝐴|

$Ejemplo$: 
(Matriz del ejemplo de Producto Elemental con Signo) 
Sumamos los productos elementales con signo obtenidos en la última columna: 
$$det (A) = 2 + 0 + 0 + 6 + 0 + 4 = 12$$

## Determinante de una matriz 2x2

Sea $A = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix}$ una matriz 2x2:

$$det(A) = a_{11} . a_{22} \text{ - } a_{21} . a_{12} $$

Ejemplo:

$M = \begin{bmatrix} -1 & 3 \\ 3 & 4 \end{bmatrix}$

$$det(M) = (−1 . 4) − (3.3) = −13$$

## Determinante de una matriz 3x3

### Regla de Sarrus

Se usa $\color{red}SOLO$ para matrices 3x3

![[Regla de Sarrus.png]]

#### Propiedades:

1) El determinante de una matriz triangular es igual al producto de los elementos de su diagonal.
   $\color{red}Demostracion$

   $A = \begin{bmatrix} -1 & 0 & 0 & 0 \\ 2 & 3 & 0 & 0 \\ 5 & 1 & -1 & 0 \\ 0 & 1 & 1 & 8 \end{bmatrix}$       $det(A) = (-1) . (3) . (-1) . 8 = 24$

2) El determinante de una matriz con una fila o una columna de ceros es cero.
   $\color{red}Demostracion$

   $A = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \\ 4 & 5 & 6 \end{bmatrix}$       $det(A) = (1) . (0) . (6) = 0$
$$Ó$$
   $B = \begin{bmatrix} 1 & 2 & 0 \\ 4 & 5 & 0 \\ 7 & 8 & 0 \end{bmatrix}$       $det(B) = (1) . (5) . (0) = 0$

3) Si una matriz cuadrada tiene dos filas o dos columnas proporcionales entonces su determinante es cero.
   $\color{red}Demostracion$

      $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 8 & 12 \\ 0 & 1 & -1 \end{bmatrix}$       $(F_{2} = 4F_{1})$ $\rightarrow$ $det(A) = 0$
$$Ó$$
       $B = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 3 & 5 \\ 1 & 1 & 1 \end{bmatrix}$       $(F_{3} = 1F_{1})$ $\rightarrow$ $det(B) = 0$

4) El determinante de una matriz es igual al determinante de su transpuesta.
   $det(A) = det(A^T)$
   $\color{red}Demostracion$

      $A = \begin{bmatrix} 1 & 2 & 3 \\ 0 & -1 & 4 \\ 2 & 0 & 5 \end{bmatrix}$      $det(A) = 27$


      $A^T = \begin{bmatrix} 1 & 0 & 2 \\ 2 & -1 & 0 \\ 3 & 4 & 5 \end{bmatrix}$      $det(A^T) = 27$

$$det(A) = det(A^T) = 27$$

#### Propiedades (relación con las operaciones elementales):

Sean $A$ y $B$ matrices cuadradas del mismo orden:

5) Si en una matriz se permutan (intercambian) dos líneas paralelas (filas o columnas), el determinante cambia de signo.
   $det(B) = det(-A)$ .
   $\color{red}Demostracion$
##### Caso con Filas

Si $A$ = $\begin{bmatrix} 1 & 2 \\ 3 & 4 \\ \end{bmatrix}$ y su $det(A) = -2$

   $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ \end{bmatrix} \sim \begin{bmatrix} 3 & 4 \\ 1 & 2 \\ \end{bmatrix}$ = B
         $(F_{1} \Leftrightarrow F_{2})$

Vemos que la $det(B) = 2$, es decir, $det(B) = -det(A)$

##### Caso con Columnas

Si $A$ = $\begin{bmatrix} 5 & 1 \\ -1 & 3 \\ \end{bmatrix}$ y su $det(A) = 16$

   $A = \begin{bmatrix} 5 & 1 \\ -1 & 3 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & 5 \\ 3 & -1 \\ \end{bmatrix}$ = B
         $(C_{1} \Leftrightarrow C_{2})$

Vemos que la $det(B) = -16$, es decir, $det(B) = -det(A)$

6) Si $B$ es la matriz que se obtiene de $A$ multiplicando una fila (o columna) de $A$ por un escalar $k$, entonces: $det(B) = kdet(A)$
   $\color{red}Demostracion$

Si $A$ = $\begin{bmatrix} 1 & 2 \\ 3 & 4 \\ \end{bmatrix}$ y su $det(A) = -2$

   $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ \end{bmatrix} \sim \begin{bmatrix} 3 & 6 \\ 3 & 4 \\ \end{bmatrix}$ = B
         $(3F_{1} \rightarrow F_{1})$

Vemos que la $det(B) = -6$, es decir, $det(B) = 3 . (-2) = 3det(A)$

7) Si $B$ es la matriz que se obtiene de $A$ cuando a una fila (o columna) de $A$ se le suma a un múltiplo de otra fila (o columna), entonces $det(A) =det(B)$.

Si $A$ = $\begin{bmatrix} 1 & 2 \\ 3 & 4 \\ \end{bmatrix}$ y su $det(A) = -2$

   $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ \end{bmatrix} \sim \begin{bmatrix} 3 & 6 \\ 3 & 4 \\ \end{bmatrix}$ = B
         $(F_{1} + 2F_{2} \rightarrow F_{1}')$

Vemos que la $det(B) = -2$, es decir, $det(B) = det(A)$

#### Propiedades:

8) Si $A$ es una matriz $nxn$ y $k$ ∈ 𝑅, $det(kA) =k^ndet(A)$. 
9) Si $A$ y $B$ son matrices cuadradas del mismo orden, entonces $det(AB) =det(A) . det(B)$.
10) Si $A$, $B$ y $C$ son matrices de $nxn$ que sólo difieren en la r-ésima línea (fila o columna), siendo la r-ésima línea de $C$ la suma de las r-ésimas líneas de $A$ y $B$, entonces:
$$det(C) = det(A) + det(B)$$

## Teorema (Relación entre determinante e inversibilidad)

$A_{nxn}$ es inversible $\color{red}\text{si y solo si}$ $det(A) ≠ 0$

$\color{red}Demostracion$

$A = \begin{bmatrix} 2 & 1 \\ 5 & 3 \\ \end{bmatrix}$ $det(A)=(2) . (3)−(5) . (1)= 6 − 5 = 1$

$$det(A)=1 ≠ 0$$
Entonces, la matriz es inversible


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