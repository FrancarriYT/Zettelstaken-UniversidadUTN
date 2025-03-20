---
date: 2025-03-19T20:57
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Definición de Límite

## Introducción

En cálculo, el concepto de **límite** es fundamental para entender cómo las funciones se comportan cuando la variable independiente se acerca a un valor específico. Los límites nos permiten analizar el comportamiento de una función cerca de un punto, incluso si la función no está definida en ese punto (Cuando la función TIENDE a ese punto).
## Definición Formal de Límite

Sea $f(x)$ una función definida en un intervalo abierto que contiene a $a$, excepto posiblemente en $a$ misma. Decimos que el **límite de $f(x)$ cuando $x$ tiende a $a$** es $L$, y lo escribimos como:

$$
\lim_{x \to a} f(x) = L
$$

si para todo $\epsilon > 0$, existe un $\delta > 0$ tal que:

$$
0 < |x - a| < \delta \implies |f(x) - L| < \epsilon
$$

En términos más simples, esto significa que podemos hacer que $f(x)$ esté tan cerca de $L$ como queramos, tomando $x$ suficientemente cerca de $a$, pero sin que $x$ sea igual a $a$.

## Interpretación Geométrica

La definición de límite se puede visualizar geométricamente:

- **Entorno de $a$**: Un intervalo $(a - \delta, a + \delta)$ alrededor de $a$.
- **Entorno de $L$**: Un intervalo $(L - \epsilon, L + \epsilon)$ alrededor de $L$.

Si para cualquier $\epsilon > 0$ podemos encontrar un $\delta > 0$ tal que todos los valores de $f(x)$ estén dentro del entorno de $L$ cuando $x$ está en el entorno de $a$, entonces el límite existe y es $L$.

## Ejemplo 1: Límite de una Función Polinómica

Consideremos la función $f(x) = x^2 - x + 2$. Queremos encontrar:

$$
\lim_{x \to 2} f(x)
$$

Solución:
1. Evaluamos la función en $x = 2$:
   $$
   f(2) = (2)^2 - (2) + 2 = 4 - 2 + 2 = 4
   $$
2. Como $f(x)$ es una función polinómica, es continua en todos los puntos, por lo que:
   $$
   \lim_{x \to 2} f(x) = f(2) = 4
   $$

## Propiedades de los Límites

1. **Límite de una constante**:
   $$
   \lim_{x \to a} c = c
   $$
2. **Límite de la función identidad**:
   $$
   \lim_{x \to a} x = a
   $$
3. **Límite de la suma**:
   $$
   \lim_{x \to a} [f(x) + g(x)] = \lim_{x \to a} f(x) + \lim_{x \to a} g(x)
   $$
4. **Límite del producto**:
   $$
   \lim_{x \to a} [f(x) \cdot g(x)] = \lim_{x \to a} f(x) \cdot \lim_{x \to a} g(x)
   $$
5. **Límite del cociente**:
   $$
   \lim_{x \to a} \frac{f(x)}{g(x)} = \frac{\lim_{x \to a} f(x)}{\lim_{x \to a} g(x)} \quad \text{(si $\lim_{x \to a} g(x) \neq 0$)}
   $$


#### Adicional
Cabe recalcar que los límites también pueden poseer las siguientes características: 
- [[Límites Laterales]]
- [[Indeterminaciones]]
#### Vease también o relacionado
. [[Ejemplos de Límite (Stewart)]]

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]]