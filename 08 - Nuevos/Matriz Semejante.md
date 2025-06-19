---
date: 2025-06-19T11:01
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Matriz Semejante

Sean $A$ y $B$ matrices cuadradas de igual orden.
Se dice que $B$ es semejante a $A$ si existe una matriz $P$ inversible tal que:

$$B = P^{-1} . A . P$$

##### Observaciones:
. Notemos que si $B$ es semejante a $A$ , entonces también se cumple que $A$ es semejante a $B$. (¿por qué?)
. Por lo tanto, también se puede decir que $A$ y $B$ son semejantes.

#### Propiedades:
Sea $T: V → W$ una transformación lineal
Sea $A$ la matriz asociada a $T$ con respecto a la base $B$ en el dominio y codominio. 
Sea $M$ la matriz asociada a $T$ con respecto a la base $B'$ en dominio y codominio. 
Sea $P$ la matriz de cambio de base de $B'$ a $B$.

Entonces se cumple que: $M = P^{-1} . A . P$
(Es decir, $A$ y $M$ son semejantes.)
$\color{red}Demostración$

$B = P^{-1} . A . P$ 
$P . B . P^{-1} = P . (P^{-1} . A . P) . P^{-1}$
$P . B . P^{-1} = A$
$\color{red}↓$       $\color{red}↓$
$\color{red}Q^{-1}$  $\color{red}Q$
$Q^{-1} . B . Q = A$ → A es semejante a B



Sea $T: V → W$ una transformación lineal
La siguiente figura describe gráficamente cómo están relacionadas las matrices $A$ y $M$ asociadas a un mismo operador lineal $T$.

![[Matriz Semejantes 1.png]]

Dado que $A$ es la matriz asociada a $T$ respecto de la base $B$ en dominio y codominio y $M$ la matriz asociada a $𝑇$ respecto a $B'$ en dominio y codominio , las siguientes relaciones son válidas para todo $x$ ∈ $V$.

. La relación $[T(x)]_B$ = $A.[x]_B$ en el gráfico está representada por:

![[Matriz Semejantes 2.png]]

. La relación $[T(x)]_{B^{’}}$ = $M.[x]_{B^{’}}$ en el gráfico está representada por:

![[Matriz Semejantes 3.png]]



Para las matrices semejantes, hay dos caminos:

![[Los dos caminos.png]]
(Vemos que hay dos caminos para ir de la matriz de coordenadas $[x]_{B^{’}}$ a la matriz de coordenadas $[T(x)]_{B^{’}}$).


### $\color{Green}\text{Camino Directo}$

![[Camino Directo 1.png]]

Un camino directo es el que está representado en la parte inferior de la figura y que nos permite llegar a $[T(x)]_{B’}$ partiendo de las coordenadas $[𝒙]_{B’}$ a través de la pre-multiplicación de dichas coordenadas por la matriz 𝑀, es decir:

$$[T(x)]_{B^{’}} = M . [x]_{B^{’}}$$


### $\color{orange}\text{Camino Indirecto}$
Un camino indirecto consistente en tres pasos:

![[Camino Indirecto (Completo).png]]

1) Partir de $[x]_{B’}$ y pre-multiplicarlo por la matriz $P$ para obtener $[x]_B$:

$$P . [x]_{B’} =  [x]_{B}$$

2) Conocido $[x]_B$ pre-multiplicarlo por $A$ para obtener $[T(x)]_B$ :

$$A . [x]_B = [T(x)]_B$$
como sabemos que “$P . [x]_{B’} =  [x]_{B}$”
$$A . (P . [x]_{B^{’}}) = [T(x)]_B$$

3) Conocido $[T(x)]_B$ pre-multiplicarlo por $P^{-1}$ para obtener $[T(x)]_{B^{’}}$ :


$$P^{-1} . [T(x)]_B = [T(x)]_{B^{’}}$$
$$P^{-1} . A . (P . [x]_{B^{’}}) = [T(x)]_{B^{’}}$$
$$P^{-1} . A . P . ([x]_{B^{’}}) = [T(x)]_{B^{’}}$$


Comparando lo obtenido en el camino directo:

$$[T(x)]_{B^{’}} = M . [x]_{B^{’}}$$

con lo obtenido en el camino indirecto:

$$[T(x)]_{B^{’}} = (P^{-1} . A . P) . ([x]_{B^{’}})$$

podemos concluir que:

$$M = P^{-1} . A . P$$
(Es decir, $A$ y $M$ son semejantes.)


#### Propiedades

![[Matriz Semejante con Identidad.png]]

. Por composición de funciones se cumple que: 
$$T = Id_2 . T . Id_1$$
En términos matriciales se cumple que:
$$M = P^{-1} . A . P$$
donde $P$ es la matriz de pasaje de $B'$ a $B$.

a) Si $A$ y $B$ son matrices semejantes de orden $n$ , entonces $det(A) = det(B)$.
$\color{red}Demostracion$
Sean $A$ y $B$ son matrices semejantes
Existe $P$ inversible tal que:

$B = P^{-1} . A . P$

Aplicamos det.
$$det(B) = det(P^{-1} . A . P)$$
$$det(B) = det(P^{-1}) . det(A) . det(P)$$
$$det(B) = \frac{1}{det(P)} . det(A) . det(P)$$
$$det(B) = det(A)$$


b) Si $A$ y $B$ son matrices semejantes de orden $n$ , entonces $A^2$ es semejante a $B^2$ .
$\color{red}Demostracion$
Sean $A$ y $B$ son matrices semejantes
Existe $P$ inversible tal que:

$B = P^{-1} . A . P$

Aplicamos Cuadrado

$$B^2 = (P^{-1} . A . P)^2$$
$$B^2 = (P^{-1} . A . P) . (P^{-1} . A . P)$$
Asociamos los $P^{-1}$ con los $P$ para que de como resultado $I$

$$B^2 =  A^2$$
→$B^2$ es semejante a $A^2$


c) Si $A$ y $B$ son matrices semejantes de orden $n$ , entonces $A^T$ es semejante a $B^T$ .
$\color{red}Demostracion$
Sean $A$ y $B$ son matrices semejantes
Existe $P$ inversible tal que:

$B = P^{-1} . A . P$

Aplicamos T

$$B^T = (P^{-1} . A . P)^T$$
$$B^T = P^T . A^T . (P^{-1})^T$$
$$B^T = P^T . A^T . (P^T)^{-1}$$
Reasginamos a $\color{red}P^T$ como $\color{red}Q^{-1}$ y a $\color{red}(P^T)^{-1}$ como $\color{red}Q$

$$B^T = Q^{-1} . A^T . Q$$
→ $B^T$ es semejante a $A^T$

 
d) Si $A$ y $B$ son matrices semejantes de orden $n$ e inversibles, entonces $A^{-1}$ es semejante a $B^{-1}$ .
e) Si $A$ y $B$ son matrices semejantes de orden $n$ , entonces $tr(A) = tr(B)$.

$\color{red}\text{Ver Demostraciones}$




---
#### Vease también o relacionado

#### Referencias