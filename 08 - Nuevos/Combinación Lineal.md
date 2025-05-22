# Definición
Sea $V$ un espacio vectorial. El vector $v$ se denomina ***combinación lineal*** de los vectores  $v_1, v_2, ... ,v_k$ si se puede expresar de la forma: $$v=c_1 v_1+ c_2 v_2  + ...  c_kv_k$$
donde $c_1, c_2, ... c_k$ son escalares que se llaman ***coeficientes*** de la combinación lineal.
Nota: si $k=1$ entonces la expresión se reduce a $v=c_1 v_1$ ; es decir, $v$ es una combinación de un solo vector si es un múltiplo escalar de $v_1$ .

**Ejemplo 1:** Todo vector $v=(a,b,c) \in \mathbb{R}^3$ se puede escribir como combinación lineal de los vectores canónicos  $\vec{i} = (1, 0, 0), \quad\vec{j} = (0, 1, 0), \quad\vec{k} = (0, 0, 1)$
En efecto, $v=(a,b,c)= a \vec{i} + b \vec{j} + c \vec{k} = a \cdot (1, 0, 0) + b \cdot (0, 1, 0) + c \cdot (0, 0, 1)$
- Una situación análoga se tiene con cualquier vector en $\mathbb{R}^2$ 

**Ejemplo 2:** Sean en $u = (1, 2, -1)$ y $v = (6, 4, 2)$ en $\mathbb{R}^3$. Demostrar que $w_1 = (9, 2, 7)$ es una combinación lineal de $u$ y $v$, y que $w_2 = (4, -1, 8)$ no es combinación lineal de $u$ y $v$.

Para que $w_1$ sea una combinación lineal de $u$ y $v$ deben existir escalares $c_1$ y $c_2$ tales que $w_1=c_1  u + c_2v$, es decir: $$(9,2,7)=c_1(1,2,-1)+ c_2(6,4,2)$$ o bien, $$(9,2,7)=(c_1+6c_2,\, 2c_1+4c_2,\, -c_1+2c_2)$$ Igualando las componentes correspondientes se obtiene: $$\left\{\begin{aligned}c_1 + 6c_2 &= 9 \\2c_1 + 4c_2 &= 2 \\- c_1 + 2c_2 &= 7\end{aligned}
\right.$$ La solución del sistema es $c_1=-3$, $c_2=2$, de modo que:$$w=-3u+2v$$
De manera semejante, para que $w_2$ sea combinación lineal de $u$ y $v$ deben existir escalares $c_1$ y $c_2$ tales que $w_2=c_1u+c_2v$; es decir, $$(4,-1,8)=c_1(1,2,-1)+c_2(6,4,2)$$ o bien $$(4,-1,8)=c_1+6c_2,\, 2c_1+4c_2,\, -c_1+2c_2)$$
Igualando las componentes correspondientes se obtiene: 
$$\left\{\begin{aligned}c_1 + 6c_2 &= 4 \\2c_1 + 4c_2 &= -1 \\- c_1 + 2c_2 &= 8\end{aligned}
\right.$$
El sistema es incompatible (comprobar), de modo que no existen los escalares $c_1$ y $c_2$. En consecuencia, $w_2$ no es combinación lineal de $u$ y $v$.

