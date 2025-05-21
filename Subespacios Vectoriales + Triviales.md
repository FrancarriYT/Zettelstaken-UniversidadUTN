---
date: 2025-05-20T19:34
Status: 
tags: []
---
**Etiquetas**: [[Espacios Vectoriales]]

# Subespacios Vectoriales

Sea $V$ un $E.V$ . Un subconjunto $S$ de $V$ se denomina **Subespacio** de $V$ si $S$ es, en sí mismo, un E.V bajo la **adición** y **multiplicación por un escalar** definidas en $V$.

![[Subespacio Vectorial.png]]
#### Propiedades:

1) Condición necesaria y suficiente (CNS):
   Un subconjunto no vacío $S$ de un espacio vectorial $V$ es un subespacio de $V$ si y sólo si se cumplen las siguientes dos condiciones:
    - Si $u$ ∈ $S$ y $v$ ∈ $S$, entonces $u + v$ ∈ $S$.                          ($S$ es cerrado bajo la adición)
    - Si $u$ ∈ $S$ y $k$ es un escalar, entonces $ku$ ∈ $S$.                ($S$ es cerrado bajo la multi. por un escalar)

$Observación$: Esta propiedad es $\color{red} \text{muy importante}$ porque nos proporciona una herramienta muy útil para analizar si un subconjunto de un E.V es o no un subespacio de él. Basta con comprobar si se cumplen o no los $A_{1}$ y $A_{6}$. Si se satisfacen esos dos axiomas, esta propiedad asegura que los otros ocho axiomas también se cumplen (no hace falta analizarlos).

2) Condición necesaria (CN):
   Si $S$ es un subespacio no vacío de un $E.V$, entonces $S$ contiene al vector nulo.

$Observación$: De acuerdo a esta propiedad, el hecho que un subconjunto de un E.V contenga al vector nulo no permite asegurar que dicho subconjunto es un subespacio, pues esta es una condición necesaria pero no suficiente. Sin embargo, si el vector nulo no pertenece al subconjunto entonces sí se puede afirmar que no es un subespacio.

3) Dado el sistema de ecuaciones $AX = 0$, siendo $A$ de orden $mxn$, su conjunto solución $S$ es un subespacio de $\mathbb{R}$ⁿ

 $\color{red}Demostraciones$


# Subespacios Vectoriales Triviales

Ejemplo Importante:
Sea $V$ un espacio vectorial. Entonces:

- El conjunto $S$ = $0$ (es decir, el conjunto cuyo único elemento es el vector nulo de $V$) es un subespacio de $V$.
- El conjunto $S$ = $V$ es un subespacio de $V$.
  
Estos dos subespacios se llaman subespacios triviales de 𝑉.

![[Subespacio Vectorial Trivial.png]]

$Ejemplo$ :
Sea $V$ un espacio vectorial. Sea $S$ = {$\vec{0}$}
Entonces, se tiene que:

- S ≠ ∅
- $\vec{0}$ + $\vec{0}$ = $\vec{0}$ ∈ $S$, es decir $S$ es cerrado para la adición.
- k$\vec{0}$ = $\vec{0}$ ∈ $S$, osea $S$ es cerrado para la multiplicación por un escalar.
  
Luego $S$ es un subespacio de $V$, cualquiera sea $V$. Recibe el nombre de **Subespacio trivial** o **no propio**. También recibe este nombre el espacio vectorial V.
  
  
  
  
  
  







---
#### Vease también o relacionado

#### Referencias