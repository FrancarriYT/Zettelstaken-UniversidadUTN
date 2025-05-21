---
date: 2025-05-20T17:50
Status: 
tags: []
---
**Etiquetas**: [[Espacios Vectoriales]]

# Espacios Vectoriales (E.V)

Sea $V$ un conjunto arbitrario no vacío de objetos sobre el que están definidas dos operaciones: la adición y la multiplicación por un escalar. Si $V$, con esas operaciones, satisface los “diez axiomas”, entonces $V$ es un **Espacio Vectorial** y los objetos en V son vectores.

![[Espacio Vectorial.png]]

## Los diez axiomas

Dados $u$, $v$ y $w$ elementos de $V$ y $k$, $h$ ∈ $\mathbb{R}$, se cumple:
Para la adición en V:
- $A_{1}$: Ley de cierre o de composición interna: Si $u$ ∈ $V$ y $v$ ∈ $V$, entonces $u + v$ ∈ 𝑽.
- $A_{2}$: La suma es **conmutativa**: $u + v$ = $v + u$
- $A_{3}$: La suma es **asociativa**: $u + (v + w)$ = $(u + v) + w$
- $A_{4}$: Existencia del **elemento neutro**: Existe $\vec{0}$ ∈ $V$ tal que para todo $u$ ∈ $V$ se cumple que $\vec{0}+ u$ = $u + \vec{0}$ = $u$ .
- $A_{5}$: Existencia de **opuestos**: Para todo $u$ ∈ $V$, existe $-u$ ∈ $V$ tal que $u + -u$ = $-u + u$ = $0$

  
Para la multiplicación por un escalar:
- $A_{6}$: **Ley de cierre** o de **composición externa**: Si $u$ ∈ $V$ y $k$ es un escalar, entonces $ku$ ∈ $V$ .
- $A_{7}$: **Asociativa mixta**: $k(hu)$ = $(kh)u$ .
- $A_{8}$: Distributiva del producto de un escalar por la suma de vectores: $k(u+v)$= $ku + kv$ .
- $A_{9}$: Distributiva del producto de la suma de escalares por un vector: $(k+h)u$= $ku + hu$ .
- $A_{10}$: $1$ . $u$ = $u$

Nota: trabajaremos con escalares reales (aunque podrían ser complejos). Si el conjunto $V$ satisface estos diez axiomas entonces escribiremos simbólicamente.
$$ \color{red}(V, +, \mathbb{R},.) \hspace{0,2cm} \text{es un Espacio Vectorial Real} $$
Para ver ejemplos: [[Ejemplos de E.V]]


#### Propiedades (E.V) :
Sea $V$ un $E.V$ cualquiera y sea $u$ ∈ $V$.
Entonces:
1) $0u$ = $0$
2) $kO$ = $O$, para cualquier $k$ ∈ $\mathbb{R}$
3) $-1u$ = $-u$
4) Si $u + v$ = $u + w$ , entonces $v = w$ , siendo $u, v, w$ ∈ $V$ .
5) Si $k$ ∈ $\mathbb{R}$ y $ku$ = $O$, entonces $k$ = $0$ o $u$ = $O$.

 $\color{red}Demostraciones$

1) 
$$\hspace{3cm} 0u + 0u = (0+0)u \hspace{3cm} \text{[Axioma 8]}$$
$$\hspace{3,5cm} = 0u \hspace{3cm} \text{[Propiedad del número 0]}$$
Por el $A_{5}$, el vector $0u$ tiene un negativo: $-0u$ . Al sumar este negativo a ambos miembros de la ultima expresión se obtiene:
$$[0u + 0u] + (-0u) = 0u + (-0u)$$
$$\text{ó}$$
$$ \hspace{5cm} 0u + [0u + (-0u)] = 0u + (-0u) \hspace{3cm} \text{[Axioma 3]} $$
$$\hspace{5cm} 0u + 0 = 0 \hspace{7,5cm} \text{[Axioma 5]}$$
$$\hspace{5cm} 0u = 0 \hspace{8,3cm} \text{[Axioma 4]}$$


2) 
$kO$ = $O$ , ∀$k$ ∈ $\mathbb{R}$
$$\hspace{1cm}\vec{O}= \vec{O} + \vec{O} \hspace{6,3cm} \text{[Axioma 3]}$$
$$k\vec{O}= k (\vec{O} + \vec{O}) \hspace{6,6cm} \text{[Axioma 7]}$$
$$k\vec{O} = k\vec{O} + k\vec{O} \hspace{6,8cm} \text{[Axioma 2]}$$
$$ k\vec{O} + (-k\vec{O}) = k\vec{O} + [k\vec{O} + (-k\vec{O})] \hspace{2,8cm} \text{[Axioma 4]} $$
$$ \vec{O} = k\vec{O} + \vec{O} \hspace{7,3cm} \text{[Axioma 3]}$$
$$\vec{O} = k\vec{O} \hspace{8,3cm} \text{[Axioma 4]}$$

3) 
Para probar $(-1)u = -u$, es necesario demostrar que $u + (-1)u = 0$ . Para ver esto, obsérvese que:  

$$u + (-1)u = 1u + (-1)u \hspace{5cm} \text{[Axioma 10]}$$
$$= (1 + (-1))u \hspace{5cm} \text{[Axioma 8]}$$
$$ = 0u \hspace{3,5cm} \text{[Propiedad de los números]}$$
$$ = 0 \hspace{7,5cm} \text{[Inciso a]}$$






















---
#### Vease también o relacionado

#### Referencias