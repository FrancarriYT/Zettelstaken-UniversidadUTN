---
date: 2025-04-28T18:03
Status: 
tags: []
---
**Etiquetas**: [[Matrices]]

# Matriz Inversa


Sea una matriz CUADRADA de orden n, se llama inversa de A a una matriz B de igual orden tal que B . A = A . B = Ɪ , se dice que B es la invertible de A 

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
### Caso 2x2
Ejemplo:

$$\text{Matriz } \begin{bmatrix} 1 & -2 \\ -3 & 4 \\ \end{bmatrix}$$

$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ -3 & 4 &\vdots 0 & 1 \\ \end{bmatrix}$$

Tomo el elemento $a_{11}$ (pivote) y si no lo tengo el elemento igual a 1, solo tengo que multiplicar la fila completa para que el pivote me quede igual a 1, con el pivote convertido en 1 solo tengo que hacer 0 a la columna a la cual pertenece el pivote y dejando la fila del mismo igual 

$$ \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ -3 & 4 &\vdots 0 & 1 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & - &\vdots - & - \\ \end{bmatrix}$$ 
Para completar los 3 elementos faltantes tengo que multiplicar el pivote por el elemento que tengo que completar, restándole la multiplicación de sus opuestos, ósea: $(a_{11}.a_{22})-(a_{12}.a_{21})$ por lo cual quedaría (1.4)-(-3.-2)= 4 - (6) = -2, ese -2 se ubica en la posición a22, el pivote siempre se multiplica por el elemento de la matriz por el cual vamos a completar  con el resultado
$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & -2 &\vdots - & - \\ \end{bmatrix}$$
Así se continua con los demás, ósea: (a11.a23)-(a21.a13) y (a11.a24)-(a21.a14) lo cual seria (1.0)-(-3.1)=3(a23) y (1.1)-(-3.0)=1(a24) quedando 
$$ \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ -3 & 4 &\vdots 0 & 1 \\ \end{bmatrix} \sim \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & -2 &\vdots 3 & 1 \\ \end{bmatrix}$$
Después se toma otro pivote en diagonal al primer pivote y multiplicamos la fila entera para que el pivote quede igual a 1, quedando así 
$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & -2 &\vdots 3 & 1 \\ \end{bmatrix}\sim -\frac{1}{2}F_{2}\to F_{2}\sim \begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$ Cuando tenemos el segundo pivote igual a 1 se repiten los pasos anteriores según la fila a la cual vamos a realizar la operación
$$\begin{bmatrix} 1 & -2 &\vdots 1 & 0 \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix} \sim \begin{bmatrix} 1 & 0 &\vdots  -- & -- \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$
Volvemos a realizar las mismas operaciones tomando el pivote de a22 y multiplicándolo por los elementos de la matriz que nos falta completar y restándolo por sus opuestos de la siguiente forma (a22.a13)-(a12.a23) y (a22.a14)-(a24.a12), quedando (1.1)-(-2.-3/2)= -2(a13) y (1.0)-(-2.-1/2)=-1(a14), quedando 
$$\begin{bmatrix} 1 & 0 &\vdots  -2 & -1 \\ 0 & 1 &\vdots -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$ La inversa de la matriz del inicio del ejemplo es el resultado de la matriz de la derecha

$$ A = \begin{bmatrix} 1 & -2 \\ -3 & 4 \\ \end{bmatrix}$$$$ A^{-1}=\begin{bmatrix} -2 & -1 \\ -\frac{3}{2} & -\frac{1}{2} \\ \end{bmatrix}$$ Para verificar resultados solo tenemos que multiplicar la matriz A por su inversa y que su resultado de la matriz Identidad (Ɪ) 

### Caso 3x3
$$\text{Matriz }_{3x3} \begin{bmatrix} 1 & -2 & 3 \\ -3 & 2 & 0 \\ 2 & 4 & 1 \end{bmatrix}$$

$$\begin{bmatrix} \color{green}1 & -2 & 3 &\vdots 1 & 0 & 0 \\ -3 & 2 & 0 &\vdots 0 & 1 & 0 \\ 2 & 4 & 1 &\vdots 0 & 0 & 1 \end{bmatrix}$$

En este caso, el elemento $a_{11}$ tiene $1$ como pivote entonces no hace falta una operación elemental. Los elementos debajo de 1 (en su columna) se harán 0 y su fila no se modificara.

$$ \begin{bmatrix} \color{green}1 & -2 & 3 &\vdots 1 & 0 & 0 \\ -3 & 2 & 0 &\vdots 0 & 1 & 0 \\ 2 & 4 & 1 &\vdots 0 & 0 & 1 \end{bmatrix} \sim  \begin{bmatrix} \color{green}1 & \color{skyblue}-2 & \color{skyblue}3 &\vdots \color{skyblue}1 & \color{skyblue}0 & \color{skyblue}0 \\ \color{red}0 & - & - &\vdots - & - & - \\ \color{red} 0 & - & - &\vdots - & - & - \end{bmatrix}$$
Luego haremos multiplicación cruzada (la multiplicación se hara en la matriz anterior y se pondrá el resultado en la matriz siguiente). Truco (la fila que modificaremos, será la fila con la cual haremos la multiplicación cruzada)

$\color{yellow}F_{2}$:
- $a_{22}$ = $(a_{11} .a_{22})-(a_{21}.a_{12})$ = (1 . 2) - (-3 . -2) = -4
- $a_{23}$ = $(a_{11}.a_{23})-(a_{21}.a_{13})$ = (1 . 0) - (-3 . 3) = 9
- $a_{24}$ = $(a_{11}.a_{24})-(a_{21}.a_{14})$ = (1 . 0) - (-3 . 1) = 3
-  $a_{25}$ = $(a_{11}.a_{25})-(a_{21}.a_{15})$ = (1 . 1) - (-3 . 0) = 1
- $a_{26}$ = $(a_{11}.a_{26})-(a_{21}.a_{16})$ = (1 . 0) - (-3 . 0) = 0

$\color{violet}F_{3}$:
- $a_{32}$ = $(a_{11} .a_{32})-(a_{31}.a_{12})$ = (1 . 4) - (2 . -2) = 8 
- $a_{33}$ = $(a_{11}.a_{33})-(a_{31}.a_{13})$ = (1 . 1) - (2 . 3) = -5
- $a_{34}$ = $(a_{11}.a_{34})-(a_{31}.a_{14})$ = (1 . 0) - (2 . 1) = -2
-  $a_{35}$ = $(a_{11}.a_{35})-(a_{31}.a_{15})$ = (1 . 0) - (2 . 0) = 0
- $a_{36}$ = $(a_{11}.a_{36})-(a_{31}.a_{16})$ = (1 . 1) - (2 . 0) = 1
  
$$ \begin{bmatrix} \color{green}1 & -2 & 3 &\vdots 1 & 0 & 0 \\ -3 & 2 & 0 &\vdots 0 & 1 & 0 \\ 2 & 4 & 1 &\vdots 0 & 0 & 1 \end{bmatrix} \sim  \begin{bmatrix} \color{green}1 & -2 & 3 &\vdots 1 & 0 & 0 \\ 0 & \color{yellow}-4 & \color{yellow}9 &\vdots \color{yellow}3 & \color{yellow}1 & \color{yellow}0 \\ \ 0 & \color{violet}8 & \color{violet}-5 &\vdots \color{violet}-2 & \color{violet}0 & \color{violet}1 \end{bmatrix}$$
Como en la fila 2 necesitamos que el elemento $a_{22}$ sea un 1, multiplicaremos $-\frac{1}{4}$$F_{2}$ . 

$$\begin{bmatrix} 1 & -2 & 3 &\vdots 1 & 0 & 0 \\ 0 & \color{yellow}1 & \color{yellow} -\frac{9}{4} &\vdots \color{yellow} -\frac{3}{4} & \color{yellow} -\frac{1}{4} & \color{yellow}0 \\ \ 0 & 8 & -5 &\vdots -2 & 0 & 1 \end{bmatrix}$$

Ahora que tenemos en $a_{22}$ un 1 como pivote, haremos los elementos de arriba y abajo se harán 0 (los de su columna) y su fila no se modificara. 

$$\begin{bmatrix} 1 & -2 & 3 &\vdots 1 & 0 & 0 \\ 0 & \color{green}1 & -\frac{9}{4} &\vdots -\frac{3}{4} & -\frac{1}{4} & 0 \\ \ 0 & 8 & -5 &\vdots -2 & 0 & 1 \end{bmatrix} \sim  \begin{bmatrix} 1 & \color{red} 0 & - &\vdots - & - & - \\ \color{skyblue}0 & \color{green}1 & \color{skyblue}-\frac{9}{4} &\vdots \color{skyblue}-\frac{3}{4} & \color{skyblue}-\frac{1}{4} & \color{skyblue}0 \\ \ 0 & \color{red} 0 & - &\vdots - & - & - \end{bmatrix}$$

Hacemos el mismo paso, haremos multiplicación cruzada.

$\color{yellow}F_{1}$:
- $a_{13}$ = $(a_{22} .a_{13})-(a_{12}.a_{23})$ = (1 . 3) - (-2 . -9/4) = -3/2
- $a_{14}$ = $(a_{22}.a_{14})-(a_{12}.a_{24})$ = (1 . 1) - (-2 . -3/4) = -1/2
- $a_{15}$ = $(a_{22}.a_{15})-(a_{12}.a_{25})$ = (1 . 0) - (-2 . -1/4) = -1/2
-  $a_{16}$ = $(a_{22}.a_{16})-(a_{12}.a_{26})$ = (1 . 0) - (-2 . 0) = 0

$\color{violet}F_{3}$:
- $a_{33}$ = $(a_{22} .a_{33})-(a_{32}.a_{23})$ = (1 . -5) - (8 . -9/4) = 13
- $a_{34}$ = $(a_{22}.a_{34})-(a_{32}.a_{24})$ = (1 . -2) - (8 . -3/4) = 4
- $a_{35}$ = $(a_{22}.a_{35})-(a_{32}.a_{25})$ = (1 . 0) - (8 . -1/4) = 2
-  $a_{36}$ = $(a_{22}.a_{36})-(a_{32}.a_{26})$ = (1 . 1) - (8 . 0) = 1

  $$\begin{bmatrix} 1 & -2 & 3 &\vdots 1 & 0 & 0 \\ 0 & \color{green}1 & -\frac{9}{4} &\vdots -\frac{3}{4} & -\frac{1}{4} & 0 \\ \ 0 & 8 & -5 &\vdots -2 & 0 & 1 \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & \color{yellow}-\frac{3}{2} &\vdots \color{yellow}-\frac{1}{2} & \color{yellow}-\frac{1}{2} & \color{yellow}0 \\ 0 & \color{green}1 & -\frac{9}{4} &\vdots -\frac{3}{4} & -\frac{1}{4} & 0 \\ \ 0 & 0 & \color{violet}13 &\vdots \color{violet}4 & \color{violet}2 & \color{violet}1 \end{bmatrix} $$

Ahora vemos que en $a_{33}$ hay un 13, tendremos que multiplicar por $\frac{1}{3}$$F_{3}$ para que $a_{33}$ sea 1.

$$\begin{bmatrix} 1 & 0 & -\frac{3}{2} &\vdots -\frac{1}{2} & -\frac{1}{2} & 0 \\ 0 & 1 & -\frac{9}{4} &\vdots -\frac{3}{4} & -\frac{1}{4} & 0 \\ \ 0 & 0 & \color{yellow}1 &\vdots \color{yellow}\frac{4}{13} & \color{yellow}\frac{2}{13} & \color{yellow}\frac{1}{13} \end{bmatrix}$$

Logramos tener en $a_{33}$ un 1 como pivote, haremos que los elementos de arriba sean 0 (los de su columna) y su fila no se modificara.

$$\begin{bmatrix} 1 & 0 & -\frac{3}{2} &\vdots -\frac{1}{2} & -\frac{1}{2} & 0 \\ 0 & 1 & -\frac{9}{4} &\vdots -\frac{3}{4} & -\frac{1}{4} & 0 \\ \ 0 & 0 & 1 &\vdots \frac{4}{13} & \frac{2}{13} & \frac{1}{13} \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & \color{red}0 &\vdots - & - & - \\ 0 & 1 & \color{red}0 &\vdots - & - & - \\ \ \color{skyblue}0 & \color{skyblue}0 & \color{green}1 &\vdots \color{skyblue}\frac{4}{13} & \color{skyblue}\frac{2}{13} & \color{skyblue}\frac{1}{13} \end{bmatrix} $$

Mismo paso, haremos multiplicación cruzada.

$\color{yellow}F_{1}$:
- $a_{14}$ = $(a_{33}.a_{14})-(a_{13}.a_{34})$ = (1 . -1/2) - (-3/2 . 4/13) = -1/26
- $a_{15}$ = $(a_{33}.a_{15})-(a_{13}.a_{35})$ = (1 . -1/2) - (-3/2 . 2/13) = -7/26
-  $a_{16}$ = $(a_{33}.a_{16})-(a_{13}.a_{36})$ = (1 . 0) - (-3/2 . 1/13) = 3/26

$\color{violet}F_{2}$:
- $a_{24}$ = $(a_{33}.a_{24})-(a_{23}.a_{34})$ = (1 . -3/4) - (-9/4 . 4/13) = -3/52
- $a_{25}$ = $(a_{33}.a_{25})-(a_{23}.a_{35})$ = (1 . -1/4) - (-9/4 . 2/13) = 5/52
-  $a_{26}$ = $(a_{33}.a_{26})-(a_{23}.a_{36})$ = (1 . 0) - (-9/4 . 1/13) = 9/52 

$$\begin{bmatrix} 1 & 0 & \frac{3}{2} &\vdots -\frac{1}{2} & -\frac{1}{2} & 0 \\ 0 & 1 & -\frac{9}{4} &\vdots -\frac{3}{4} & -\frac{1}{4} & 0 \\ \ 0 & 0 & 1 &\vdots \frac{4}{13} & \frac{2}{13} & \frac{1}{13} \end{bmatrix} \sim \begin{bmatrix} 1 & 0 & 0 &\vdots \color{yellow}-\frac{1}{26} & \color{yellow}-\frac{7}{26} & \color{yellow}\frac{3}{26} \\ 0 & 1 & 0 &\vdots \color{violet}-\frac{3}{52} & \color{violet}\frac{5}{52} & \color{violet}\frac{9}{52} \\ \ 0 & 0 & \color{green}1 &\vdots \frac{4}{13} & \frac{2}{13} & \frac{1}{13} \end{bmatrix} $$

Una vez hecho todo esto, podemos decir que la matriz inversa es:

$$A^{-1} = \begin{bmatrix} -\frac{1}{26} & -\frac{7}{26} & \frac{3}{26} \\  -\frac{3}{52} & \frac{5}{52} & \frac{9}{52} \\  \frac{4}{13} & \frac{2}{13} & \frac{1}{13} \end{bmatrix}$$
