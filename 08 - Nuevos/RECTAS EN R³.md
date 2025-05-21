# Ecuación vectorial de la recta (o paramétrica vectorial)
Sea *l* una recta en el espacio tridimensional que pasa por el punto $P_0\left( X_0, Y_0, Z_0 \right)$
y es paralela al vector no nulo $v=(a,b,c)$. La recta *l* contiene al punto $P\left( x, y, z \right)$ para los que el vector $\overrightarrow{P_0P}$ es paralelo a $v$, es decir, para los que existe un escalar $t$ tal que: $\overrightarrow{P_0P}$$=tv$.
Además, por definición de suma de vectores, tenemos que $\overrightarrow{OP} = \overrightarrow{OP_0} + \overrightarrow{P_0P}$ o que $\overrightarrow{P_0P} = \overrightarrow{OP} - \overrightarrow{OP_0}$


![[Pasted image 20250511163637.png]]

De donde obtenemos que la ecuación vectorial (o paramétrica vectorial) de una recta $l$ en 𝑅3 es:  $$\overrightarrow{OP} = \overrightarrow{OP_0} + t \cdot \overrightarrow{P_0P}, \quad t \in \mathbb{R}$$$$(x,y,z)=\left( x_0, y_0, z_0 \right) + t \cdot \left( v_1, v_2, v_3 \right),\quad t \in \mathbb{R}$$
donde $P_0$ es un punto conocido de la recta y $v$ es el ***vector director*** paralelo a la recta $l$ 
# Ecuaciones cartesianas paramétricas
De la ecuación vectorial de una recta 𝑙 en 𝑅3, igualamos componentes y obtenemos:
$$
\left\{
\begin{aligned}
x &= x_0 + t \cdot v_1 \\
y &= y_0 + t \cdot v_2 \\
z &= z_0 + t \cdot v_3
\end{aligned}
\right., \quad t \in \mathbb{R}
$$
## Ángulo director
Es el ángulo que forma la recta con cada uno de los ejes cartesianos. Es decir, es buscar el ángulo de la dirección de la recta con cada uno de los ejes cartesianos.
# Ecuación simétrica de la recta en 𝑅3
A partir de las ecuaciones cartesianas de la recta en 𝑅3, despejamos el parámetro $t$ (siempre que $(v_1, v_2, v_3) \neq 0$) 

$$
\begin{aligned}
t &= \dfrac{x - x_0}{v_1} \\
t &= \dfrac{y - y_0}{v_2} \\
t &= \dfrac{z - z_0}{v_3}
\end{aligned}
\Rightarrow
\dfrac{x - x_0}{v_1} = \dfrac{y - y_0}{v_2} = \dfrac{z - z_0}{v_3}
$$
# Posiciones relativas de dos rectas en 𝑅2 o 𝑅3
- Dos rectas son ***paralelas*** si sus vectores directores son paralelos, es decir, si sus vectores directores son múltiplos escalares entre ellos. 
- Dos rectas son ***perpendiculares*** si sus vectores directores son ortogonales, es decir, si el producto escalar entre ellos es cero.
# Posiciones relativas de rectas en el espacio
- ***Coplanares*** (están en el mismo plano): pueden ser paralelas disjuntas, paralelas coincidentes o secantes.
- ***Alabeadas*** (en diferentes planos).  
# Angulo entre dos rectas
Sean $r_1$ y $r_2$ rectas, el ángulo entre ellas es el menor de los ángulos que forman dichas rectas entre sí. 
![[Pasted image 20250511173538.png]] 
Si $v_1$ y $v_2$ vectores directores de $r_1$ y $r_2$ respectivamente, entonces:
$$
\alpha = \arccos\left( \dfrac{\vec{v_1} \cdot \vec{v_2}}{ \left\| \vec{v_1} \right\| \cdot \left\| \vec{v_2} \right\| } \right), \quad 0 \leq \alpha \leq 90^\circ
$$
Si el ángulo entre los vectores directores es obtuso, debemos buscar su suplemento.
![[Pasted image 20250511174221.png]] 
$$
\alpha = 180^\circ - \beta
$$
