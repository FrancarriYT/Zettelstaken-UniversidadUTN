## Método matricial inverso

Este método se basa en la propiedad ya vista:  

Si A nxn es una matriz inversible, entonces para cada Bnx1, el sistema A.X = B tiene exactamente una única solución y ésta es: X = A-1B.

Ejemplo: Resuelve el siguiente SEL

     x - z  = -1
     2y + z = 2
     x -3y + z = 1

1) Como A es de orden 3x3, obtenemos su determinante: det(A) = 7  
Observamos que det(A) ≠ 0, entonces A es inversible y en consecuencia  
podemos hallar la solución del sistema utilizando el método matricial.  
Método matricial inverso  

Para el sistema:
     x - z  = -1
     2y + z = 2
     x -3y + z = 1 

2) Hallamos la inversa de la matriz A:

$$ A^{-1}=\begin{bmatrix} 5/7 & 3/7 & 2/7 \\ 1/7 & 2/7 & -1/7 \\ -2/7 & 3/7 & 2/7 \\ \end{bmatrix}$$
3) Calculamos la solución del sistema:
$$X=A^{-1}.B$$ $$ X=\begin{bmatrix} 5/7 & 3/7 & 2/7 \\ 1/7 & 2/7 & -1/7 \\ -2/7 & 3/7 & 2/7 \\ \end{bmatrix}.\begin{bmatrix} -1 \\ 2 \\ 1 \end{bmatrix}$$
$$X=\begin{bmatrix} 3/7 \\ 2/7 \\ 10/7 \end{bmatrix}\to S= \begin{Bmatrix} \begin{bmatrix} 3/7 \\ 2/7 \\ 10/7 \end{bmatrix}\end{Bmatrix}$$ 