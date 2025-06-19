---
date: 2025-06-18T21:36
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Matriz Asociada a una TL

Sea $T: V → W$ una transformación lineal, $B$ una base del dominio y $B'$ una base del codominio.

La matriz asociada a $T$ con respecto a las bases $B$ en el dominio y $B'$ en el codominio la encontramos de la siguiente manera:

1. Buscamos las imágenes de los vectores de la base del dominio.
2. Buscamos los vectores de coordenadas de dichas imágenes en la base del codominio.
3. Armamos la matriz cuyas columnas son los vectores de coordenadas, en el orden dado.

### Definición:
Sea $T: V → W$ una transformación lineal
Sean $B$ ={$v_1$, $v_2$, ... , $v_n$} una base ordenada del dominio y $B$ ={$w_1$, $w_2$, ... , $w_m$} una base ordenada del codominio.

La $\color{lightblue}\text{matriz asociada a T con respecto a las bases B en el dominio y B' en el codominio}$ es la matriz $A_{mxn}$ dada por:

$A = [[T(v_1)]_{B’} \text{ } \text{ } [T(v_2)]_{B’} \text{ ... } [T(v_n)]_{B’}]$

(La matriz asociada a una T.L con respecto a las bases canónicas en dominio y codominio se llama $\color{lightblue}\text{matriz asociada estándar}$).


#### Propiedades:

Sea $T: V → W$ una transformación lineal y sea $A$ la matriz asociada a $T$ con respecto a las bases $B$ en el dominio y $B'$ en el codominio.

Entonces, para cualquier $v$ ∈ $V$, se cumple que:

$[T(v)]_{B’} = A[v]_B$

(esto es la representacion matricial de T)


Sea $T:\mathbb{R}^n → \mathbb{R}^m$ una transformación lineal y sea $A$ la matriz asociada a $T$ con respecto a las bases canónicas en dominio y codominio, es decir, $\color{pink}\text{sea A es la matriz estándar de T}$.

Entonces, para cualquier $v$ ∈ $\mathbb{R}^n$, se cumple que:
$$T(v) = Av$$





---
#### Vease también o relacionado

#### Referencias