# Forma normal de la ecuación un plano de 𝑅3
Un plano en el espacio tridimensional se puede especificar proporcionando su inclinación (especificar un vector no nulo perpendicular al plano, denominado ***normal***) y uno de sus puntos. ![[Pasted image 20250511183056.png]]
Si armamos el vector $\overrightarrow{P_0P}$ , éste debe ser paralelo al plano, o sea, perpendicular al vector normal del plano:
$$
\begin{array}{c}
P(x, y, z) \in \pi \;\Leftrightarrow\; \overrightarrow{P_0P} \perp \vec{n} \;\Leftrightarrow\; \overrightarrow{P_0P} \cdot \vec{n} = 0 \\
(x - x_0,\; y - y_0,\; z - z_0) \cdot (a,\; b,\; c) = 0 \\
a(x - x_0) + b(y - y_0) + c(z - z_0) = 0 \\
ax + by + cz - ax_0 - by_0 - cz_0 = 0 \\
ax + by + cz = d
\end{array}
$$ 
Suponer que se desea encontrar el punto $P_0(x_0,y_0,z_0)$ y cuya normal es el vector $n=(a,b,c)$
El plano consta de los puntos $P(x,y,z)$ para los cuales el vector $\overrightarrow{P_0P}$ es ortogonal a $n$; es decir; $$\vec{n} \cdot \overrightarrow{P_0P} = 0$$
Como $\overrightarrow{P_0P}$ = $(x-x_0, y-y_0, z-z_0)$, podemos escribir: 
$$a(x-x_0), b(y-y_0), c(z-z_0)=0$$
# Ecuación general de un plano en 𝑅3
Si a, b, c y d son constantes y no todas las constantes a, b y c son iguales a cero, entonces la grafica de la ecuación $$ax+by+cz=d$$ es un plano cuya normal es el vector $n=(a,b,c)$ 
# Ecuación vectorial de un plano en 𝑅3
$$(x,y,z)=(x_0,y_o,z_0) + t(u_1,u_2,u_3)+ s(v_1,v_2,v_3)$$
Donde: 
- $P_0 (x_0, y_0, z_0)$ un punto conocido del plano 𝜋. 
- $u=(u_1, u_2, u_3)$≠𝟎 y 𝒗= (𝒗𝟏,𝒗𝟐,𝒗𝟑)≠𝟎 vectores no paralelos entre ellos y paralelos al plano 𝜋. 
- 𝑃(𝑥,𝑦,𝑧) un punto cualquiera del plano 𝜋.
![[Pasted image 20250511190553.png]]

# Ecuaciones cartesianas de un plano en 𝑅3
De la ecuación vectorial igualamos componentes y obtenemos:
$$
\left\{
\begin{array}{l}
x = x_0 + t \cdot u_1 + s \cdot v_1 \\
y = y_0 + t \cdot u_2 + s \cdot v_2 \\
z = z_0 + t \cdot u_3 + s \cdot v_3
\end{array}
\right.
\quad \text{con } s, t \in \mathbb{R}
$$
# Posiciones relativas entre planos
- Dos planos son ***paralelos*** si sus vectores normales son paralelos, es decir, si uno es múltiplo escalar del otro. 
- Dos planos son ***perpendiculares*** u ortogonales si sus vectores normales son ortogonales, es decir, si su producto escalar es cero.
# Angulo entre dos planos
El ángulo que forman dos planos es el ángulo agudo que forman sus vectores normales. Así:
$$
\alpha = \arccos\left( \frac{ \vec{n}_1 \cdot \vec{n}_2 }{ \left\| \vec{n}_1 \right\| \cdot \left\| \vec{n}_2 \right\| } \right)
\quad \text{siempre que } 0 \leq \alpha \leq 90^\circ
$$
![[Pasted image 20250511193504.png]]
Si el ángulo entre los vectores normales es obtuso, debemos buscar su suplemento.
$$
\alpha = 180^\circ - \beta
$$
![[Pasted image 20250511193643.png]]
# Posiciones relativas entre recta y plano
- Sean $r$ una recta y 𝑢 su vector director. Sea 𝜋 un plano y 𝑛 su vector normal. Entonces: 
$$
r \parallel \pi \quad \text{si } \vec{u} \perp \vec{n} \quad \text{es decir   } \vec{u} \cdot \vec{n} = 0
$$
- Sean $r$ una recta y 𝑢 su vector director. Sea 𝜋 un plano y 𝑛 su vector normal. Entonces:
$$
r \perp \pi \quad \text{si } \vec{u} \parallel \vec{n}, \quad \text{es decir, } \vec{u} = k \cdot \vec{n}, \quad k \in \mathbb{R}
$$
# Angulo entre recta y plano
El ángulo entre una recta y el plano es el complemento del ángulo que se forma entre la normal del plano y la dirección de la recta, siempre que este ángulo sea agudo:
$$
\theta = 90^\circ - \alpha \quad \text{donde } \alpha = \arccos\left( \frac{\vec{n} \cdot \vec{u}}{ \left\| \vec{n} \right\| \cdot \left\| \vec{u} \right\| } \right)
$$
![[Pasted image 20250511194650.png]]
Si el ángulo entre la normal del plano y la dirección de la recta es obtuso, entonces:
$$
\eta = \beta - 90^\circ \quad \text{donde } \beta \text{ es el ángulo entre el vector normal al plano y el director de la recta.}
$$
![[Pasted image 20250511194944.png]]