---
date: 2025-04-28T18:09
Status: 
tags: []
---
**Etiquetas**: [[Sistemas de Ecuaciones Lineales (SEL) 1]]

# Sistemas Cuadrados


Teorema: Si $A$ es una matriz inversible o no singular, el sistema lineal dado por $AX = B$ es SCD de solución única.
$$X=A^{-1}.B$$
recíprocamente: 
$$A^{-1}.X=B$$ 
Por hipótesis, $A$ es inversible. Multiplicando a ambos miembros a la izquierda por $A^{-1}$ .
$$A^{-1}(A.X)=A^{-1}.B$$ Aplicando propiedad asociativa de la multiplicación de matrices.

$$(A^{-1}.A)X=A^{-1}.B$$ Por definición de matrices inversible

$$I.X=A^{-1}.B$$
La matriz identidad es el elemento neutro en el producto de matrices, entonces

$$X=A^{-1}.B$$

Como la matriz inversa $A^{-1}$ es única, $X$ es la única solución del sistema lineal y el sistema es compatible determinado. Caso particular: SEL cuadrado homogéneo representado por         A . X = O. 

En este caso, $X = A^{-1} . O$, luego $X = O$ es la única solución, llamada **solución trivial**.
