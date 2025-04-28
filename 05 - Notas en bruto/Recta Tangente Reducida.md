---
date: 2025-03-26T19:08
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Recta Tangente Reducida

## Expresión con Diferencial h
Si definimos $h = x - a$ (equivalentemente $x = a + h$), la pendiente de la recta secante $PQ$ se reescribe como:

$$
m_{PQ} = \frac{f(a+h) - f(a)}{h}
$$

Donde:
- $P = (a, f(a))$
- $Q = (a+h, f(a+h))$

## Pendiente de la Tangente (Límite alternativo)
Cuando $h \to 0$ ($x \to a$), obtenemos la pendiente de la recta tangente:

$$
m = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}
$$


---

## Ejemplo (Stewart, Ej. 2)
**Problema**: Hallar la ecuación de la recta tangente a $y = \frac{3}{x}$ en $(3,1)$.

**Solución**:
1. Definimos $f(x) = \frac{3}{x}$
![[RectaTangenteReducidaEjemplo.png]]
2. Calculamos la pendiente con $h$:
   $$
   m = \lim_{h \to 0} \frac{f(3+h) - f(3)}{h} = \lim_{h \to 0} \frac{\frac{3}{3+h} - 1}{h}
   $$
3. Simplificamos:
   $$
   = \lim_{h \to 0} \frac{3 - (3+h)}{h(3+h)} = \lim_{h \to 0} \frac{-h}{h(3+h)} = -\frac{1}{3}
   $$
4. Ecuación de la recta:
   $$
   y - 1 = -\frac{1}{3}(x - 3) \implies x + 3y - 6 = 0
   $$

Esta expresión equivale a la **razón de cambio instantánea** en $x = a$.

---
#### Vease también o relacionado
- [[Recta Secante y Tangente]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.7)