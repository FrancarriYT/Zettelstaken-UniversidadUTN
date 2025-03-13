---
date: 2025-03-13T20:06
Status: 
tags: []
---
**Etiquetas**: [[Matemática]]

# Funciones Pares e Impares

Las funciones pueden clasificarse como **pares**, **impares** o **ninguna de las dos**, dependiendo de su simetría respecto al eje $y$ o al origen. Esta clasificación es útil para simplificar cálculos y entender el comportamiento de las funciones.

---

## Definición de Funciones Pares

Una función $f(x)$ es **par** si cumple la siguiente condición para todo $x$ en su dominio:

$$
f(-x) = f(x)
$$

### Características de las Funciones Pares
- **Simetría**: Son simétricas respecto al eje $y$.
- **Ejemplos comunes**:
  - $f(x) = x^2$ (función cuadrática).
![[Parábola.png]]
  - $f(x) = \cos(x)$ (función coseno).

### Ejemplo
Para $f(x) = x^2$:
- $f(-x) = (-x)^2 = x^2 = f(x)$.
- Por lo tanto, $f(x)$ es una función par.

---

## Definición de Funciones Impares

Una función $f(x)$ es **impar** si cumple la siguiente condición para todo $x$ en su dominio:

$$
f(-x) = -f(x)
$$

### Características de las Funciones Impares
- **Simetría**: Son simétricas respecto al origen $(0, 0)$.
- **Ejemplos comunes**:
  - $f(x) = x^3$ (función cúbica).
  - $f(x) = \sin(x)$ (función seno).

### Ejemplo
Para $f(x) = x^3$:
- $f(-x) = (-x)^3 = -x^3 = -f(x)$.
- Por lo tanto, $f(x)$ es una función impar.

---

## Funciones que no son Pares ni Impares

Una función puede **no ser par ni impar** si no cumple ninguna de las dos condiciones anteriores. Por ejemplo:

- $f(x) = x^2 + x$:
  - $f(-x) = (-x)^2 + (-x) = x^2 - x \neq f(x)$ (no es par).
  - $f(-x) = x^2 - x \neq -f(x)$ (no es impar).

---

## Propiedades de las Funciones Pares e Impares

1. **Suma de funciones**:
   - Par + Par = Par.
   - Impar + Impar = Impar.
   - Par + Impar = Ni par ni impar (en general).

2. **Producto de funciones**:
   - Par × Par = Par.
   - Impar × Impar = Par.
   - Par × Impar = Impar.

3. **Composición de funciones**:
   - La composición de dos funciones pares es par.
   - La composición de dos funciones impares es impar.
   - La composición de una función par y una impar es par.

---

## Aplicaciones de las Funciones Pares e Impares

1. **Simplificación de integrales**:
   - Si $f(x)$ es par, entonces:
     $$
     \int_{-a}^{a} f(x) \, dx = 2 \int_{0}^{a} f(x) \, dx.
     $$
   - Si $f(x)$ es impar, entonces:
     $$
     \int_{-a}^{a} f(x) \, dx = 0.
     $$

2. **Series de Fourier**:
   - Las funciones pares se representan solo con términos de coseno.
   - Las funciones impares se representan solo con términos de seno.

---

## Véase también o relacionado
- [[Funciones: Definición y Dominio]]
- [[Simetría de Funciones]]
- [[Gráficas de Funciones]]
- [[Integrales de Funciones Pares e Impares]]

---
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]].
- [[Thomas, G. B. Cálculo, una variable. 12ª Ed]].