# Clasificación de Matrices 

- ### Matriz Fila (F) 
Las matrices filas son las que en su orden solo tiene 1xm 

![[Pasted image 20250325165519.png]]  

- ### Matriz Columna (C) 
Las matrices columna son las que en su orden solo tiene nx1 

![[Pasted image 20250325165727.png]] 

- ### Matriz Identidad (Ɪ)
Es una matriz cuadrada (orden n) en donde todos los elementos de la digital principal igual a 1 y el resto de los elementos 0

![[Pasted image 20250325170054.png]] 

- ### Matriz Nula 
Es una matriz de orden nxm donde todos los elementos que la conforman son iguales a 0

![[Pasted image 20250325182653.png]] 


- ### Matriz Diagonal (D) 
Es una matriz cuadrada (nxn) donde todos los elementos que están fuera de la diagonal principal son iguales a 0 y el resto de los elementos de cualquier numero (la matriz identidad es una matriz diagonal) 

![[Pasted image 20250325170514.png]] 

Ejemplo: 
![[Pasted image 20250325171052.png]] 

- ### Matriz Escalar 
Es una matriz diagonal cuyo elementos de la diagonal principal son todos iguales

![[Pasted image 20250325173008.png]] 

- ### Matriz Triangular Superior (MTS) 
Es una matriz cuadrada donde todos los elementos por debajo de la diagonal son iguales a 0 y el resto cualquier número 

![[Pasted image 20250325170753.png]] 

Ejemplo:
![[Pasted image 20250325171005.png]]  



- ### Matriz Triangular Inferior (MTI)
Todos los elementos por encima de la diagonal principal son igual a 0 y el resto cualquier número 

![[Pasted image 20250325171323.png|300]]  

Ejemplo: 
![[Pasted image 20250325171436.png|300]]



- ### Matriz Transpuesta 
$$M^{T}$$
Es una matriz de orden inverso tal que (aij=bij)
La matriz transpuesta se obtiene de intercambiar filas por columnas. Si la matriz A tiene de orden nxm la matriz B tiene de orden mxn 

![[Pasted image 20250325174058.png|500]]  

Propiedades: 
$$\left ( A^{T} \right )^{T}=A$$
$$\left ( A^{-1} \right )^{T}=\left ( A^{-1} \right )^{T}$$
$$\left ( A^{T}.A^{-T} \right )=A^{T-T}=Ɪ$$
$$ \left ( A . B \right )^{T}=A^{T}.B^{T}$$
$$\left ( A\pm B \right )^{T}=A^{T} \pm B^{T} $$
$$\left ( A^{k} \right )^{T}=\left ( A^{T} \right )^{k}$$
$$I^{T}=I$$
$$\left ( MTS \right )^{T}=MTI$$
$$\left ( MTI \right )^{T}=MTS$$
$$D^{T}=D$$


- ### Matriz Simétrica 
Es una cuadrada en donde su transpuesta es igual a la matriz original. Una matriz transpuesta se obtiene al intercambiar filas por columnas, en simbolos una simetrica tendra que
i x j = j x i

![[Pasted image 20250325175720.png]] 

Ejemplo: 
![[Pasted image 20250325175916.png]]



- ### Matriz Antisimetrica 
Es una matriz cuadrada A que es igual a la opuesta de su transpuesta, es decir: 
$$A=-A^{T}$$
$$A=\begin{bmatrix} a_{11} & a_{12} \\ a_{21}& a_{22} \\ \end{bmatrix} A^{T}=\begin{bmatrix} a_{11} & a_{21} \\ a_{12} & a_{22} \\ \end{bmatrix} -A^{T}=\begin{bmatrix} -a_{11} & -a_{21} \\ -a_{12}& -a_{22} \\ \end{bmatrix}$$ Ejemplo: 
![[Pasted image 20250325182515.png]] 

- ### Matriz Equivalente o Semejante 
A es semejante de B (A∼B), amabas matrices de igual orden, se dice que A es equivalente a B cuando esta última se obtiene mediante una o unas operaciones elementales aplicada a la matriz B
 
Ejemplo:


- ### Matriz Elemental 
Sea una matriz cuadrada que se obtiene al realizarse una y solo una operación elemental a la matriz Identidad 

![[Pasted image 20250325191513.png]]  

- ### Matriz Escalonada
Es una matriz escalonada por filas si se cumple las siguientes condiciones: 

1) Si una fila consta completamente de ceros, esta misma se encontrara en la parte de abajo de la matriz 
2) En cada fila no nula, el primer elemento no nulo será igual 1 (principal o pivote) 
3) En cada fila no nula, el primer elemento no nulo se encontrara más a la derecha que el primer elemento no nulo de la fila anterior 

Ejemplos:
$$\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ \end{bmatrix} Escalonada$$
$$\begin{bmatrix} 1 & 1 & 0 & 2 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ \end{bmatrix} Escalonada$$
$$\begin{bmatrix} 3 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 2 \\ \end{bmatrix} No Escalonada$$
$$\begin{bmatrix} 2 & 0\\ 0 & 1 \\ 0&0 \\ \end{bmatrix} NoEscalonada$$


- ### Matriz Escalonada-Reducida 
Una matriz es escalonada y reducida por filas si satisface que: 

1) Esta en forma escalonada por filas
2) Cada fila que tiene a un 1 principal tiene ceros en todos los otros lugares

Ejemplos: 
![[Pasted image 20250325193822.png]] 

- ***Rango de una Matriz Escalonada o Escalonada Reducida*** 
Dada una matriz de orden nxm se llama rango de A al número de filas NO NULAS que tenga una matriz escalonada equivalente de A. Es decir el rango de una matriz es el número de pivotes que presenta la matriz A al escalonarla

Ejemplo:
$$A=\begin{bmatrix} 1 & 2 \\ 0 & 0 \\ \end{bmatrix} \mapsto p(A)=1$$
$$A=\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 2 \\ 0&0 &0 \\ \end{bmatrix} \mapsto p(A)=2$$
El rango de la matriz Identidad es equivalente al orden que esta misma tiene: 

$$I=\begin{bmatrix} 1 & 0&0 \\ 0& 1 & 0\\ 0&0 &1 \\ \end{bmatrix}\mapsto p(A)=3$$
