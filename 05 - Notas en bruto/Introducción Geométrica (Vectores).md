---
date: 2025-05-02T11:49
Status: 
tags: []
---
**Etiquetas**: [[Vectores y Espacios Vectoriales]]

# Vector

Es un segmento dirigido que corresponde a un desplazamiento desde un punto $A$ hasta otro punto $B$.

El vector de $A$ a $B$ se simboliza $AB$, donde el punto $A$ (punto inicial u origen) y el punto $B$ (punto terminal o extremo del vector).

#### Desde el punto de vista algebraico:

Un vector en el plano es un par ordenado de números reales. Se simboliza:
$\vec{v}$ = $(v_{1}, v_{2}, v_{3}, ……, v_{n})$ o bien $\vec{v}$ = $\begin{bmatrix} v_{1} \\ v_{2} \\ . \\ . \\ v_{n} \end{bmatrix}$

## Norma de un vector

Es la longitud de un vector.
Dado $v = v_{1}, v_{2}, ...,v_{n}$ ∈ $R$ⁿ

$||v|| = +\sqrt{v_{1}^{ 2} + v_{2}^{ 2} + v_{3}^{ 2} + ... + v_{n}^{ 2}}$ 

#### Propiedades
Sea $v$ un vector de Rⁿ y $k$ un escalar real.

- $||k . v|| = |k| . ||v||$
- $||v|| ≥ 0$
- Desigualdad triangular: Para todos los vectores $u$ y $v$ de $R^n$ se verifica que:
  $||u+v|| ≤ ||u|| + ||v||$

## Distancia entre dos puntos

$P_{1}$ y $P_{2}$ es la norma del vector $\overrightarrow{P_{1}P_{2}}$ .

## Distancia euclidiana entre vectores: 

La distancia entre dos vectores $u$ y $v$ se define como: 
$d(u,v)$ = $||u - v||$



# Vectores en R²

Estos se pueden representar como:

![[Representacion de los Vectores en R2.png]]
($v$ y $w$ son representaciones del mismo vector)

### Componentes de un vector
$v = (x_{1};x_{2})$ 
$v = x_{1}\text{  i} + x_{2}\text{  j}$ 
$v = x_{1}x_{0} + x_{2}y_{0}$ 

### Norma (R²)

$||v|| = \sqrt{x_{1}^{ 2} + x_{2}^{ 2}}$ 

### Distancia entre Puntos (R²)
Si $P_{1}(x_{1};y_{1})$ y $P_{2}(x_{2};y_{2})$ son dos puntos del plano, el vector $\overrightarrow{P_{1}P_{2}}$ = $( x_{2}-x_{1};y_{2}-y_{1})$. 

$d(\overrightarrow{P_{1}P_{2}})$ =  $\sqrt{(x_{2}-x_{1})^{2} + (y_{2}-y_{1})^{2}}$



# Vectores en R³

![[Representacion de los Vectores en R3.png]]
$i=(1,0,0)$ ; $j=(0,1,0)$ ; $k=(0,0,1)$

### Componentes de un vector 
$u = (u_{1} ; u_{2} ; u_{3})$
$u= u_{1}\text{  i} + u_{2}\text{  j} + u_{3}\text{  k}$

### Norma (R³)

$||u|| = \sqrt{x_{1}^{ 2} + x_{2}^{ 2} + x_{3}^{ 2}}$ 

### Distancia entre Puntos (R³)
Si $P_{1}(x_{1};y_{1};z_{1})$ y $P_{2}(x_{2};y_{2};z_{2})$ son dos puntos del plano, el vector $\overrightarrow{P_{1}P_{2}}$ = $(x_{2}-x_{1};y_{2}-y_{1};z_{2}-z_{1})$. 

$d(\overrightarrow{P_{1}P_{2}})$ =  $\sqrt{(x_{2}-x_{1})^{2} + (y_{2}-y_{1})^{2} + (z_{2}-z_{1})^{2}}$



# Vectores en Rⁿ

Todo lo visto en $R^{2}$ o en $R^3$ vale para vectores con $n$ componentes.

$v$, es un vector de $R^n$ si tiene “$n$” componentes, es decir si $v$ = $(v_{1}, v_{2}, v_{3}, ……, v_{n})$

$$R^n=\begin{Bmatrix} \overrightarrow{v}= (v_{1}, v_{2}, v_{3}, ……, v_{n}) = \begin{bmatrix} v_{1} \\ v_{2} \\ . \\ . \\ v_{n} \end{bmatrix} ,v_{1}, v_{2}, v_{3}, ……, v_{n} \text{ ∈ } \mathbb{R} \end{Bmatrix}$$

### Norma (Rⁿ)

$||v|| = +\sqrt{v_{1}^{ 2} + v_{2}^{ 2} + v_{3}^{ 2} + ... + v_{n}^{ 2}}$ 







---
#### Vease también o relacionado

#### Referencias