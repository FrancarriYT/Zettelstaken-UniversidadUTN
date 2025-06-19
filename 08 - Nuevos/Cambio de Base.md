---
date: 2025-06-19T10:42
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Cambio de Base

Sea $V$ un espacio vectorial y sean $B$ y $B'$ dos bases distintas de $V$.

La $\color{lightblue}\text{matriz de cambio de base}$ de $B$ a $B'$ (en ese orden) es la matriz $P$ asociada al operador lineal identidad $Id: V → V$ con respecto a la base $B$ en el dominio y $B'$ en el codominio.

$P$ también se llama $\color{lightblue}\text{matriz de pasaje}$ o $\color{lightblue}\text{matriz de transición}$ de $B$ a $B'$.

La matriz $P$ de cambio de base de $B$ a $B'$ es la matriz asociada al operador lineal identidad $Id: V → V$ con respecto a la base $B$ en el dominio y $B'$ en el codominio.

La matriz de cambio de base de $B$ a $B'$ es la matriz $P$ que se obtiene de la siguiente forma:

- Buscamos las coordenadas de los vectores de la base $B$ en la base $B'$ y armamos los respectivos vectores de coordenadas. 
- Armamos la matriz $P$ cuyas columnas son los vectores de coordenadas encontrados.

#### Propiedades

a)
Sea $V$ un espacio vectorial y sea $P$ la matriz de cambio de base de $B$ a $B'$ .
Entonces, para cualquier $v$ ∈ $V$, se cumple que:

$[v]_{B’} = P[v]_{B}$

(Observamos que, conocido el vector de coordenadas de un vector en la base $B$, al pre-multiplicarlo por $P$ obtenemos las coordenadas del vector en la base $B'$).

b)
Sea $V$ un espacio vectorial y sean $B$ y $B'$ dos bases distintas de $V$.
Sea $P$ la matriz de cambio de base de $B$ a $B'$ .

Entonces:
- $P$ es inversible
- La inversa $P^{-1}$ es la matriz de cambio de base de $B'$ a $B$.







---
#### Vease también o relacionado

#### Referencias