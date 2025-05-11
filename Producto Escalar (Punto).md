---
date: 2025-05-11T16:05
Status: 
tags: []
---
**Etiquetas**: [[Vectores y Espacios Vectoriales]]

# Producto Escalar (Punto)

Sean $u$ y $v$ vectores en Rⁿ ,es decir, de componentes $u=(u_{1},u_{2},u_{3},..., u_{n})$ y $v=(v_{1},v_{2},v_{3},..., v_{n})$. 
El producto escalar entre $u$ y $v$ se define como:

$u.v= u_{1}.v_{1}+u_{2}.v_{2}+u_{3}.v_{3}+...+u_{n}.v_{n}$

#### Propiedades
Sea $u$ y $v$ vectores de Rⁿ y $k$ un escalar real.

a) $u.v$ = $v . u$ 
b) $u.(v + w)$ = $u.v + u.w$
c) $k(u.v)$ = $(ku).v$ = $u.(kv)$
d) $u.u ≥0$ y además $u.u = 0$ si y sólo si $u = 0$.

Otra expresión de la norma a partir del producto punto:

$||u|| = \sqrt{u.u}$
$||u||^2 = u.u$

Si $u$ y $v$ son vectores en $R$² o $R$³ y $θ$ es el ángulo entre ellos, entonces el producto punto o escalar se puede calcular como:

$u \cdot v =\begin{cases}\|u\| \cdot \|v\| \cdot \cos\theta & \text{si } u \ne 0 \text{ y } v \ne 0 \\0 & \text{si } u = 0 \text{ o } v = 0\end{cases}$

## Ángulo entre vectores no nulos

El ángulo $θ$ entre dos vectores $u$ y $v$ no nulos en $R$² o $R$³ es el ángulo que cumple que:

$cos(θ) = \frac{u.v}{||u|| . ||v||}$ y $0°≤θ≤180°$

$Ejemplo$: 
$u=(1,2,3)$, $v=(-1,0,1)$ 

$u.v=1.(-1)+2.0+3.1$ = $-1+0+3$ = $2$
$‖𝑢‖$ = $\sqrt{1^{ 2} + 2^{ 2} + 3^{ 2}}$ = $\sqrt{14}$
$‖v‖$ = $\sqrt{(-1)^{ 2} + 0^{ 2} + 1^{ 2}}$ = $\sqrt{2}$

$cos(θ) = \frac{2}{\sqrt{14} . \sqrt{2}}$ 
$θ = cos^{-1} (\frac{2}{\sqrt{14} . \sqrt{2}})$ 
$θ = 67,79°$

Si β es el ángulo entre $u$ y $v$
 
$Cos$ β$<0$, $u$ y $v$ forman un ángulo obtuso, $u.v<0$ 
$Cos$ β$>0$ forman un ángulo agudo, $u.v>0$ 
$Cos$ β=$0$ forman un ángulo recto, $u.v =0$






---
#### Vease también o relacionado

#### Referencias