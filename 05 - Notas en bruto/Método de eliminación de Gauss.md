## Método de Gauss 

1. Escriba la matriz aumentada del sistema de ecuaciones lineales.  

2. Use operaciones elementales de filas para reducir la matriz aumentada a su forma escalonada.  

3. Con sustitución hacia atrás, resuelva el sistema equivalente que corresponda a la matriz escalonada. 

- Ejemplo: 

    x - 2y + 3z = 0 
    2x + y – z = -1
    3x – y + 2z = -1

a) Se escribe la matriz ampliada del SEL A’ = A|B, siendo A la matriz de coeficientes y B la de términos independientes, o sea

$$\begin{bmatrix} 1 & -2 & 3 & | & 0 \\ 2 & 1 & -1 & | & -1 \\ 3 & -1 & 2 & | & -1 \\ \end{bmatrix}$$


Para escalonar la matriz primero se hace (-2) veces la fila 1 más la fila 2 y el resultado se coloca en la fila 2 y (-3) veces la fila 1 más la fila 3 y el resultado se coloca en la fila 3 

$$\begin{bmatrix} 1 & -2 & 3 & | & 0 \\ 0 & 5 & -7 & | & -1 \\ 0 & 5 & -7 & | & -1 \\ \end{bmatrix}$$

Luego se suma a la fila 3, (-1) vez la fila 2, obteniéndose 

$$\begin{bmatrix} 1 & -2 & 3 & | & 0 \\ 0 & 1 & -7/5 & | & -1/5 \\ 0 & 0 & 0 & | & 0 \\ \end{bmatrix}$$

que es la forma escalonada de la matriz ampliada de 3x4

Se indica que el SEL dado es equivalente al obtenido mediante la eliminación gaussiana de la siguiente forma:

$$\begin{bmatrix} x & -2y & 3z & | & 0 \\ 2x & y & -z & | & -1 \\ 3x & -y & 2z & | & -1 \\ \end{bmatrix} \Leftrightarrow \begin{bmatrix} x & -2y & 3z & | & 0 \\ & y & -7/5z & | & -1/5 \\ \end{bmatrix}$$

Se observa que:
 1) rango (A) = 2 

- 2 filas no nulas en la matriz a la izquierda de la línea vertical con rayas por tramos, A es de 3x3

1) rango(A’) = 2 

- 2 filas no nulas en la matriz ampliada, sin la separación de la línea vertical punteada, A’ es de 3x4

1) rango(A) = rango(A’) < n = 3

- Por el teorema de Rouché – Frobenius, el SEL dado es compatible indeterminado, es decir, tiene infinitas soluciones.

El grado de indeterminación o grados de libertad del SEL está dado por:
$$g = n – rango (A) = 3 – 2 = 1$$ 