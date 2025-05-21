---
date: 2025-05-21T19:30
Status: 
tags: []
---
**Etiquetas**: [[Espacios Vectoriales]]

# Independencia Lineal

Un conjunto de vectores $S = \{\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_r\}$ en un espacio vectorial $V$ es:

- **Linealmente Independiente (LI)**: Si la única solución para  
  $$\color{pink}{k_1\mathbf{v}_1 + k_2\mathbf{v}_2 + \dots + k_r\mathbf{v}_r = \mathbf{0}}$$  
  es $k_1 = k_2 = \dots = k_r = 0$.

- **Linealmente Dependiente (LD)**: Si existe alguna solución no trivial (al menos un $k_i \neq 0$).
#### Representación Geométrica en $\mathbb{R}^2$
![[IndependenciaLineal.png]]
#### Representación Geométrica en $\mathbb{R}^3$
![[IndependenciaLinealEnR3.png]]
## Teorema (Caracterización de Dependencia)
Un conjunto $S$ con $r \geq 2$ vectores es:
- **LD** $\iff$ Al menos un vector en $S$ es combinación lineal de los demás.  
- **LI** $\iff$ Ningún vector en $S$ es combinación lineal de los demás.

**Demostración**:  
Para $S$ LD, existe $k_i \neq 0$ tal que:  
$$\mathbf{v}_i = -\sum_{j \neq i} \left(\frac{k_j}{k_i}\right) \mathbf{v}_j.$$
## Ejemplos

### Ejemplo 1 (Conjunto LD en $\mathbb{R}^4$)

**Relación de dependencia**:  
**Vectores**:
- $\color{yellow}{\mathbf{v}_1} = (2, -1, 0, 3)$
- $\color{green}{\mathbf{v}_2} = (1, 2, 5, -1)$
- $\color{red}{\mathbf{v}_3} = (7, -1, 5, 8)$

**Paso 1**: Plantear la combinación lineal igual a cero:
$$
k_1{\color{orange}\mathbf{v}_1} + k_2{\color{green}\mathbf{v}_2} + k_3{\color{red}\mathbf{v}_3} = \mathbf{0}
$$


**Paso 2**: Construir la matriz ampliada (sistema homogéneo):
$$
\left[\begin{array}{ccc|c}
\color{orange}{2} & \color{green}{1} & \color{red}{7} & 0 \\
\color{orange}{-1} & \color{green}{2} & \color{red}{-1} & 0 \\
\color{orange}{0} & \color{green}{5} & \color{red}{5} & 0 \\
\color{orange}{3} & \color{green}{-1} & \color{red}{8} & 0
\end{array}\right]
$$

**Paso 3**: Reducción por Gauss-Jordan:
1. **Fila 1 como pivote**:
   - $F_2 \leftarrow F_2 + \frac{1}{2}F_1$
   - $F_4 \leftarrow F_4 - \frac{3}{2}F_1$

2. **Fila 2 como pivote**:
   - Eliminar en $F_3$ y $F_4$

**Matriz final escalonada**:
$$
\left[\begin{array}{ccc|c}
2 & 1 & 7 & 0 \\
0 & 2.5 & 2.5 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0
\end{array}\right]
$$

**Solución**:
- Variable libre: $\color{purple}{k_3 = t}$
- $k_2 = -t$ (de $2.5k_2 + 2.5t = 0$)
- $k_1 = 3t$ (de $2k_1 + (-t) + 7t = 0$)

**Relación de dependencia** (tomando $t=1$):
$$
\boxed{3\color{orange}{\mathbf{v}_1} - \color{green}{\mathbf{v}_2} + \color{red}{\mathbf{v}_3} = \mathbf{0}}
$$

### Ejemplo 2 (Conjunto LD en $P_2$)
Dados los polinomios:
- $\color{orange}{p_1} = 1 - x$
- $\color{green}{p_2} = 5 + 3x - 2x^2$
- $\color{red}{p_3} = 1 + 3x - x^2$

**Paso 1**: Establecer la combinación lineal igual al polinomio nulo:
$$
k_1{\color{orange}p_1} + k_2{\color{green}p_2} + k_3{\color{red}p_3} = 0
$$

**Paso 2**: Desarrollar y agrupar por términos semejantes:
$$
k_1(1 - x) + k_2(5 + 3x - 2x^2) + k_3(1 + 3x - x^2) = 0 + 0x + 0x^2
$$

**Paso 3**: Igualar coeficientes correspondientes (principio de identidad de polinomios):

**Sistema de ecuaciones**:
1. **Término independiente** ($x^0$):
   $$k_1 + 5k_2 + k_3 = 0$$
2. **Coeficiente de $x$**:
   $$-k_1 + 3k_2 + 3k_3 = 0$$
3. **Coeficiente de $x^2$**:
   $$-2k_2 - k_3 = 0$$

**Paso 4**: Resolver el sistema con fracciones exactas:

**Matriz ampliada**:
$$
\left[\begin{array}{ccc|c}
1 & 5 & 1 & 0 \\
-1 & 3 & 3 & 0 \\
0 & -2 & -1 & 0
\end{array}\right]
$$

**Reducción Gauss-Jordan**:
1. **Primera operación**: $F_2 \leftarrow F_2 + F_1$
   $$
   \left[\begin{array}{ccc|c}
   1 & 5 & 1 & 0 \\
   0 & 8 & 4 & 0 \\
   0 & -2 & -1 & 0
   \end{array}\right]
   $$

2. **Segunda operación**: $F_2 \leftarrow \frac{1}{8}F_2$
   $$
   \left[\begin{array}{ccc|c}
   1 & 5 & 1 & 0 \\
   0 & 1 & \frac{1}{2} & 0 \\
   0 & -2 & -1 & 0
   \end{array}\right]
   $$

3. **Tercera operación**: $F_3 \leftarrow F_3 + 2F_2$
   $$
   \left[\begin{array}{ccc|c}
   1 & 5 & 1 & 0 \\
   0 & 1 & \frac{1}{2} & 0 \\
   0 & 0 & 0 & 0
   \end{array}\right]
   $$

4. **Cuarta operación**: $F_1 \leftarrow F_1 - 5F_2$
   $$
   \left[\begin{array}{ccc|c}
   1 & 0 & -\frac{3}{2} & 0 \\
   0 & 1 & \frac{1}{2} & 0 \\
   0 & 0 & 0 & 0
   \end{array}\right]
   $$

**Solución general**:
- $k_3 = t$ (variable libre)
- $k_2 = -\frac{1}{2}t$
- $k_1 = \frac{3}{2}t$

**Relación de dependencia** (con $t=2$ para eliminar fracciones):
$$
\boxed{3{\color{orange}p_1} - {\color{green}p_2} + 2{\color{red}p_3} = 0}
$$

**Verificación explícita**:
$$
3({\color{orange}1 - x}) - ({\color{green}5 + 3x - 2x^2}) + 2({\color{red}1 + 3x - x^2}) = (3 - 5 + 2) + (-3x - 3x + 6x) + (2x^2 - 2x^2) = 0
$$
**Interpretación algebraica**:
1. **Equivalencia polinómica**: Dos polinomios son idénticos si y solo si todos sus coeficientes coinciden.
2. **Dependencia lineal**: La existencia de soluciones no triviales confirma que ${\color{red}p_3} = -\frac{3}{2}{\color{orange}p_1} + \frac{1}{2}{\color{green}p_2}$.
3. **Base geométrica**: Los vectores de coeficientes $(1,-1,0)$, $(5,3,-2)$, y $(1,3,-1)$ están en el mismo plano en $\mathbb{R}^3$.]
Gráfico en $\mathbb{R}^2$ del polinomio: 
![[DependenciaLinealPolinómica.png]]
En la figura se puede ver la función P(x) que es la combinación lineal hallada y como es una recta cuya ecuación es y=0 y se proyecta a lo largo de todo el dominio.

Gráfico en $\mathbb{R}^3$ de plano de los vectores de coeficientes:
![[PlanoDeVectoresLinealesDep.png]]
### Ejemplo 3 (Conjunto LI en $\mathbb{R}^3$)
Vectores canónicos:  
$\mathbf{i} = (1, 0, 0)$,  
$\mathbf{j} = (0, 1, 0)$,  
$\mathbf{k} = (0, 0, 1)$.  

**Solución única**:  
$k_1\mathbf{i} + k_2\mathbf{j} + k_3\mathbf{k} = \mathbf{0} \implies k_1 = k_2 = k_3 = 0$.

![[IndependenciaDelVectorUnitario.png]]

---
#### Vease también o relacionado

#### Referencias
- [[Howard Anton. Álgebra Lineal. 5ª Edición]] (5.3)