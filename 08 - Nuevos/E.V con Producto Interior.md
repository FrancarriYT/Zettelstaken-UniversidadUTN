---
date: 2025-06-17T19:24
Status: 
tags: []
---
**Etiquetas**: [[Espacios Vectoriales]]

# E.V con Producto Interior

Sea $V$ un espacio vectorial. Sean 𝑢, 𝑣, 𝑤 vectores de 𝑉 y k un escalar real. 
Se llama $\color{lightblue}\text{Funcion Producto Interior}$ a una función que a cada par de vectores $u$ y $v$ de $V$ le asocia un número real denotado por $<u, v>$ que verifica los siguientes axiomas:

- $A_{1}$: Axioma de simetría: $<u, v>$ = $<v, u>$
- $A_{2}$: Axioma de aditividad: $<u + v, w>$ = $<u, w>$ + $<v, w>$
- $A_{3}$: Axioma de la homogeneidad: $<k . u, v>$ = $k . <u, v>$
- $A_{4}$: Axioma de positividad: $<u, u>$ ≥ $0$ y $<u, u>$ = $0$ sii $u$ = 0

---
#### Recordamos (Propiedades del producto escalar):
Sea $u$ y $v$ vectores de $\mathbb{R}^n$ y $k$ un escalar real.

a) $u.v$ = $v . u$ 
b) $u.(v + w)$ = $u.v + u.w$
c) $k(u.v)$ = $(ku).v$ = $u.(kv)$
d) $u.u ≥0$ y además $u.u = 0$ si y sólo si $u = 0$.

---

#### Propiedades:
Sea $V$ un E.V con una función producto interior y sean $u$, $v$, $w$ vectores de $V$ y $k$ ∈ $\mathbb{R}$. Entonces se cumple que:

a) $<u,0>$ = $0$

$\color{red}Demostración$

$<u, \overrightarrow{0}>$ = $<\overrightarrow{0}, u>$ = $<0 . v , u>$ = $0 . <v,u>$ = 0

$=_1$ : Por Ax. de Simetria
$=_2$ : Para cualquier $v$ ∈ $V$, por propiedad de E.V (veremos que 0 sera un escalar k)
$=_3$ : Por Ax. de Homogeneidad
(en el $=_4$ veremos que 0 es un k ∈ $\mathbb{R}$ y lo mismo para $<v,u>$)

b) $<u,v + w>$ = $<u,v> + <u, w>$ (aditividad a derecha)

$\color{red}Demostración$

$<u,v+w>$ = $<u+w, u>$ = $<v,u> + <w,u>$ = $<u,v> + <u,w>$ 




c) $<u, k. v>$ = $k . <u, v>$ (homogeneidad a la derecha)



Ejemplo:

1) Ejemplo Basico

Sea $V$ = $\mathbb{R}^2$ con las operaciones usuales y sean $u$ y $v$ vectores de $\mathbb{R}^2$ . Un producto interior en $\mathbb{R}^2$ es el producto escalar definido por:

$$<u, v> \text{ = } u . v \text{ = } u_1v_1 + u_2v_2$$

$A_{1}$) ¿Simetría: $<u, v>$ = $<v, u>$?

$<u, v>$   = $u_1 . v_1$ + $u_2 . v_2$
        = $v_1 . u_1$ + $v_2 . u_2$
        = $<v, u>$

$\therefore$ Se cumple el Ax. 1

$A_{2}$) ¿Aditividad: $<u + v, w>$ = $<u, w>$ + $<v, w>$?

$<u + v, w>$   = $(u_1 + v_1) . w_1$ + $(u_2 . v_2) . w_2$
        = $(u_1 . w_1 + v_1 . w_1)$ + $(u_2 . w_2 + v_2 . w_2)$
        = $<u, w> + <v, w>$

$\therefore$ Se cumple el Ax. 2

 $A_{3}$) Homogeneidad: $<k . u, v>$ = $k . <u, v>$

$<k . u, v>$   = $k . u_1 . v_1$ + $k . u_2 . v_2$
        = $k . (u_1 . v_1$ + $u_2 . v_2$)
        = $k . <u, v>$

$\therefore$ Se cumple el Ax. 3

$A_{4}$) ¿Positividad: $<u, u>$ ≥ $0$ y $<u, u>$ = $0$ sii $u$ = 0?

$<u, u>$   = $u_1 . u_1$ + $u_2 . u_2$
        = $u_1^2 + u_2^2$ ≤ 0
           ≤0 y ≤0

y $<u, u>$ = $0$ sii $u$ = 0?

$\therefore$ Se cumple el Ax. 4

Básicamente, este ejercicio cumple todos los Axiomas. Asi que es un P.I

2) Con $\mathbb{R}^n$
Para $V$ = $\mathbb{R}^n$ con las operaciones usuales, el producto escalar es un producto interior que también suele llamarse $\color{lightblue}\text{Producto Interior Euclidiano}$ y cuando no se explicita otro PI se utiliza éste.

3) Caso Especifico
Sea $V$ = $\mathbb{R}^2$ con las operaciones usuales y sean $u$ y $v$ vectores de $\mathbb{R}^2$ . La función definida por:

$$<u, v> \text{ = } 2 . u_1v_1 -3 . u_2v_2$$

$A_{4}$) ¿Positividad: $<u, u>$ ≥ $0$ y $<u, u>$ = $0$ sii $u$ = 0?

$<u, u>$   = $2 . u_1^2$ - $3 . u_2^2$ (no siempre es positivo es cero)

Si $u$ = (1,2)

$<u, u>$   = $2 . 1_1^2$ - $3 . 2_2^2$ = -10 ≤ 0

$\therefore$ No se verifica el Ax. 4

4) Caso Especifico (2)
Sea $V$ = $\mathbb{R}^3$ con las operaciones usuales y sean $u$ y $v$ vectores de $\mathbb{R}^3$ . La función definida por:
$$<u, v> \text{ = } 5 . u_1v_1 + u_2v_2 + \color{red}0 . u_3 . v_3$$ Revisamos el Ax. 4)

$A_{4}$) ¿Positividad: $<u, u>$ ≥ $0$ y $<u, u>$ = $0$ sii $u$ = 0?

$<u, v> \text{ = } 5 . u_1^2 + u_2^2$ ≥ 0   (Se cumple la primera parte)
si u = (0, 0, 4), ent. $<u,u> = 5 . 0^2 + 0^2 = 0$ 
pero u ≠ (0,0,0)
(pero no se cumple el “si y solo si”

$\therefore$ No se verifica el Ax. 4

Entonces, <u,v> no es P.I












---
#### Vease también o relacionado

#### Referencias