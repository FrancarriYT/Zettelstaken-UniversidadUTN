---
date: 2025-03-30T21:19
Status: 
tags:
---
**Etiquetas**: [[Demostraciones, Inducciones y Recurrencias]]

# Métodos de demostración

Una demostración de una proposición universal
verdadera es un argumento sistemático que establece
la veracidad de la misma.

Si $\forall x: P(x) \to Q(x)$ es una proposición verdadera✔️, los métodos de demostración son:

## ✔️Directo: 

Se parte de la verdad de $\forall x: P(x)$ y usando definiciones, leyes y propiedades ya demostradas se debe llegar a la verdad de $\forall x: Q(x)$.

## ✔️Contrarrecíproco:

Se prueba por el método directo que $\forall x: (\neg Q(x) \to \neg P(x))$ es verdadera.

## ✔️Contradicción (Absurdo):

Se parte de la verdad de $\forall x: (P(x) \land \neg Q(x))$ y usando definiciones, leyes y propiedades ya demostradas se debe llegar a una contradicción o absurdo ($R \land \neg R$).

## ✔️De Existencia:

Se utiliza para demostrar la verdad de $\exists x: P(x)$. Basta con encontrar un elemento $a$ del universo tal que $P(a)$ sea verdadero (constructiva). O bien se puede demostrar que $\neg [\exists x: P(x)]$ conduce a una contradicción (no constructiva).

## ✔️Por Casos:

Se utiliza para demostrar la verdad de proposiciones de la forma: 
### $p_1$ $\lor$ $p_2$ $\lor$ $\cdots$ $\lor$ $p_n$ $\to$ $q$

Para ello se utiliza su equivalencia lógica con la proposición:

### ($p_1$ $\to$ $q$) $\land$ ($p_2$ $\to$ $q$) $\land$ $\cdots$ $\land$ ($p_n$ $\to$ $q$)

### En cambio si $\forall_x$: ($P(x)$ $\to$ $Q(x)$) es una proposición falsa❌:

## ❌REFUTACIÓN:

Basta exhibir un elemento 𝒂 del universo del discurso, para el cual 𝑷(𝒂) es verdadera y 𝑸(𝒂) falsa, lo cual permite mostrar que la proposición ∃𝒙: 𝑷(𝒙) ∧ $\neg$𝑸(𝒙) es verdadera. Por lo tanto, se está refutando una proposición universal mostrando un contraejemplo.


#### Vease también o relacionado

#### Referencias