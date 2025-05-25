---
date: 2025-05-25T19:40
Status: 
tags: []
---
**Etiquetas**: [[Espacios Vectoriales]]

# Espacio Generado

## Propiedad
Si $v_1, v_2, ... v_k$ son vectores en un espacio vectorial $V$, entonces: 
***a)*** El conjunto $W$ de todas las combinaciones lineales de $v_1, v_2, ... v_k$ es un subespacio de $V$.
***b)*** $W$ es el menor subespacio de $V$ que contiene a $v_1, v_2, ... v_k$ en el sentido de que cualquier otro subespacio de $V$ que contenga a $v_1, v_2, ... v_k$ debe contener a $V$.

 ***Demostración de a)*** Para demostrar que $W$ es un subespacio de $V$, es necesario probar que es cerrado bajo la adición y multiplicación escalar. En $W$ existe por lo menos un vector, a saber, 0, ya que $0=0v_1+0v_2+...0v_k$. Si $u$ y $v$ son vectores en $W$, entonces: $$u=c_1v_1+c_2v_2+...c_rv_r$$ y $$v=k_1v_1+k_2v_2+...k_rv_r$$
 donde $c_1,c_2,...c_r$ y $k_1,k_2,...k_r$ son escalares. Por consiguiente,
 $$u+v=(c_1+k_1)v_1+(c_2+k_2)v_2+...(c_r+k_r)v_r$$
 y, para cualquier escalar $k$ $$ku=(kc_1)v_1+(kc_2)v_2+...+(kc_r)v_r$$
 Así, $u+v$ y $ku$ son combinaciones lineales de $v_1, v_2,...v_r$, y, en consecuencia, están en $W$. Por tanto, $W$ es cerrado bajo la adición y multiplicación escalar.
 
***Demostración de b)*** Cada vector $v_i$ es una combinación lineal de $v_1,v_2,..v_r$, ya que es posible escribir $$v_i=0v_1+0v_2+...+1v_i+...+0v_r$$
Por consiguiente, en el subespacio de $W$ están todos y cada uno de los vectores $v_1, v_2, ..., v_r$. Sea $W’$ cualquier otro subespacio que contiene a $v_1, v_2, ..., v_r$. Como $W’$ es cerrado bajo la adición y multiplicación escalar, debe contener todas las combinaciones lineales de $v_1, v_2, ..., v_r$. Así, $W’$ contiene a cada vector de $W$.

# Definición
Sea $V$ un espacio vectorial y sea $H = \{v_1, v_2, \dots, v_k\}$ un conjunto de vectores de 𝑉. El conjunto 𝑊 de todas las combinaciones lineales de $v_1, v_2,..., v_k$ se denomina espacio generado por $v_1, v_2,..., v_k$ y se dice que los vectores $v_1, v_2,..., v_k$  generan a 𝑊, o que $v_1, v_2,..., v_k$ es un conjunto generador de 𝑊. Lo anotamos: $H =𝑔𝑒𝑛(H) =𝑔𝑒𝑛(v_1, v_2,..., v_k)$

**Ejemplo 1:** Si $v_1$ y $v_2$ son vectores no colineales en $\mathbb{R}^3$ con puntos iniciales en el origen, entonces $𝑔𝑒𝑛(v_1, v_2)$ , que consta de las combinaciones lineales $kv_1, + kv_2$, es el plano determinado por $v_1$ y $v_2$ (figura 5a). De manera semejante, si $v$ es un vector diferente de cero en $\mathbb{R}^2 \ o \ \mathbb{R}^3$ , entonces el $𝑔𝑒𝑛(v)$, que es el conjunto de todos los múltiplos escalares $kv$, es la recta determinada por $v$ (figura 5b).
![[Pasted image 20250522000624.png]]

**Ejemplo 2:** Determinar si $v_1=(1,1,2), v_2=(1,0,1)$ y $v_3=(2,1,3)$ generan el espacio vectorial $\mathbb{R}^3$.
Solución: Es necesario determinar si un vector arbitrario $b=(b_1,b_2,b_3)$ en $\mathbb{R}^3$ se puede expresar como una combinación lineal. $$b=k_1v_1+k_2v_2+k_3v_3$$
de los vectores $v_1,v_2$ y $v_3$. 
Expresando esta ecuación en términos de las componentes se obtiene $$(b_1,b_2,b_3)=k_1(1,1,2)+k_2(1,0,1)+k_3(2,1,3)$$ o $$(b_1,b_2,b_3)=(k_1+k_2+2k_3,\,k_1+k_3,\, 2k_1+k_2+3k_3)$$ o $$
\left\{
\begin{aligned}
k_1 + k_2 + 2k_3 &= b_1 \\
k_1 + k_3 &= b_2 \\
2k_1 + k_2 + 3k_3 &= b_3
\end{aligned}
\right.
$$

El problema se reduce entonces a determinar si este sistema es compatible para todos los valores de $b_1, b_2$ y $b_3$. Este sistema es compatible para todo $b_1, b_2$ y $b_3$ si y sólo si la matriz de coeficientes $$A = \begin{bmatrix}
1 & 1 & 2 \\
1 & 0 & 1 \\
2 & 1 & 3
\end{bmatrix}$$ es invertible. Pero $det(A)=0$, de modo que $A$ no es invertible; en consecuencia, $v_1,v_2$ y $v_3$ no generan $\mathbb{R}^3$ 

## Propiedad
Si $S= \{v_1, v_2, \dots, v_k\}$ y $S’= \{w_1, w_2, \dots, w_k\}$ son dos conjuntos de vectores en un espacio vectorial $V$, entonces $$𝑔𝑒𝑛\{v_1, v_2, \dots, v_k\}=𝑔𝑒𝑛\{w_1, w_2, \dots, w_k\}$$
si y solo si todo vector en $S$ es una combinación lineal de los vectores en $S’$ y, recíprocamente, todo vector en $S’$ es una combinación lineal de los vectores en $S$.

---
#### Vease también o relacionado

#### Referencias