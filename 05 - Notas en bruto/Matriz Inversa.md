# Matriz Inversa 

Sea una matriz CUADRADA de orden n, se llama inversa de A a una matriz B de igual orden tal que B . A = A . B = Ɪ , se dice que B es la investible de A 

$$\begin{bmatrix} 2 & -3 &\vdots 1 & 0 \\ 0 & 5 &\vdots 0 & 1 \\ \end{bmatrix} \sim \frac{1}{2}F_{1}\to F_{1}\sim \begin{bmatrix} 1 & -\frac{3}{2} & \vdots \frac{1}{2} & 0 \\ 0 & 5 & \vdots 0 & 1 \\ \end{bmatrix}$$
$$\begin{bmatrix} 1 & -\frac{3}{2} & \vdots \frac{1}{2} & 0 \\ 0 & 5 & \vdots 0 & 1 \\ \end{bmatrix} \sim \frac{1}{5}F_{2}\to F_{2} \sim \begin{bmatrix} 1 & -\frac{3}{2} & \vdots \frac{1}{2} & 0 \\ 0 & 1 & \vdots 0 & \frac{1}{5} \\ \end{bmatrix}$$
$$\begin{bmatrix} 1 & -\frac{3}{2} & \vdots \frac{1}{2} & 0 \\ 0 & 1 & \vdots 0 & \frac{1}{5} \\ \end{bmatrix} \sim F_{1}+\frac{3}{2}F_{2}\to F_{1}\sim \begin{bmatrix} 1 & 0 & \vdots \frac{1}{2} & \frac{3}{10} \\ 0 & 1 & \vdots 0 & \frac{1}{5} \\ \end{bmatrix}$$

Se puede verificar con la siguiente expresión
$$ A^{-1}.A=I$$ $$\begin{bmatrix} \frac{1}{2} & \frac{3}{10} \\ 0 & \frac{1}{5} \\ \end{bmatrix}. \begin{bmatrix} 2 & -3 \\ 0 & 5 \\ \end{bmatrix} = I_{2x2}$$ 

- ### Propiedades: 
Sean A,B,C matrices regulares ( inversible o no singular y k un escalar) tendremos:
$$ 1) I^{-1}=I $$
$$ 2) \left ( A^{-1} \right )^{-1}=A$$
$$ 3) \left ( A.B \right )^{-1}=B^{-1}.A^{-1}$$
$$ 4) \left ( k.A \right )^{-1}=k^{-1}.A^{-1}=\frac{1}{k}.A^{-1}$$
$$ 5) \left ( A^{n} \right )^{-1}=\left ( A^{-1} \right )^{n}$$
 6) El producto entre matrices inversible es otro matriz inversible

## Metodo Gauss-Jordan (Juampa ElPre)

1) Obtener la forma escalonada reducida de la matriz [ A ].[ Ɪ ]
2) Si la forma escalonada tiene una fila de ceros, entonces A no es inversible 
3) Si es equivalente por filas a la matriz identidad, entonces la matriz escalonada reducida de [ A ].[ Ɪ ] es:
$$[ A ].[I^{-1} ]$$
Ejemplo:

$$Matriz \begin{bmatrix} 1 & -2 \\ -3 & 4 \\ \end{bmatrix}$$

$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ -3 & 4 &\vdots 0 & 1 \\ \end{bmatrix}$$

Tomo el elemento a11 (pivote) y si no lo tengo el elemento igual a 1 solo tengo que multiplicar la fila completa para que el pivote me quede igual a 1, con el pivote convertido en 1 solo tengo que hacer 0 a la columna a la cual pertenece el pivote y dejando la fila del mismo igual 

$$ \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ -3 & 4 &\vdots 0 & 1 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & - &\vdots - & - \\ \end{bmatrix}$$ 
Para completar los 3 elementos faltantes tengo que multiplicar el pivote por el elemento que tengo que completar, restándole la multiplicación de sus opuestos, ósea: (a11.a22)-(a12.a21) por lo cual quedaría (1.4)-(-3.-2)= 4 - (6) = -2, ese -2 se ubica en la posición a22, el pivote siempre se multiplica por el elemento de la matriz por el cual vamos a completar  con el resultado
$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & -2 &\vdots - & - \\ \end{bmatrix}$$
Así se continua con los demás, ósea: (a11.a23)-(a21.a13) y (a11.a24)-(a21.a14) lo cual seria (1.0)-(-3.1)=3(a23) y (1.1)-(-3.0)=1(a24) quedando 
$$ \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ -3 & 4 &\vdots 0 & 1 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & -2 &\vdots 3 & 1 \\ \end{bmatrix}$$
Después se toma otro pivote en diagonal al primer pivote y multiplicamos la fila entera para que el pivote quede igual a 1, quedando así 
$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & -2 &\vdots 3 & 1 \\ \end{bmatrix}\sim -\frac{1}{2}F_{2}\to F_{2}\sim \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$ Cuando tenemos el segundo pivote igual a 1 se repiten los pasos anteriores según la fila a la cual vamos a realizar la operación
$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix} \sim \begin{bmatrix} 1 & 0 &\vdots  -- & -- \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$
Volvemos a realizar las mismas operaciones tomando el pivote de a22 y multiplicándolo por los elementos de la matriz que nos falta completar y restándolo por sus opuestos de la siguiente forma (a22.a13)-(a12.a23) y (a22.a14)-(a24.a12), quedando (1.1)-(-2.-3/2)= -2(a13) y (1.0)-(-2.-1/2)=-1(a14), quedando 
$$\begin{bmatrix} 1 & 0 &\vdots  -2 & -1 \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$ La inversa de la matriz del inicio del ejemplo es el resultado de la matriz de la derecha

$$ A = \begin{bmatrix} 1 & -2 \\ -3 & 4 \\ \end{bmatrix}$$$$ A^{-1}=\begin{bmatrix} -2 & -1 \\ -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$ Para verificar resultados solo tenemos que multiplicar la matriz A por su inversa y que su resultado de la matriz Identidad (Ɪ) 