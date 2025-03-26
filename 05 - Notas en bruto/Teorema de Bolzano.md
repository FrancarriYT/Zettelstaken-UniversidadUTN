---
date: 2025-03-26T08:34
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Teorema de Bolzano
![[TeoremaDeBolzano.png]]
## Enunciado Formal
Sea $f: [a,b] \rightarrow \mathbb{R}$ una función que satisface:
1. **Continua** en el intervalo cerrado $[a,b]$
2. **Cambio de signo**: $f(a) \cdot f(b) < 0$

Entonces, existe al menos un $c \in (a,b)$ tal que:
$$
f(c) = 0
$$

## Relación con el Teorema del Valor Intermedio
El Teorema de Bolzano es un **caso particular** del Teorema del Valor Intermedio cuando:
- $N = 0$
- Se exige explícitamente cambio de signo ($f(a) \cdot f(b) < 0$)

## Ejemplo Clásico
**Problema**: Demostrar que la ecuación $x^3 + x - 1 = 0$ tiene al menos una raíz real en $(0,1)$

**Solución**:
1. Definimos $f(x) = x^3 + x - 1$
2. Verificamos continuidad: Función polinómica → continua en todo $\mathbb{R}$
3. Evaluamos en los extremos:
   $$
   f(0) = 0^3 + 0 - 1 = -1 < 0 \\
   f(1) = 1^3 + 1 - 1 = 1 > 0
   $$
4. Aplicamos Bolzano:
   - $f(0) \cdot f(1) = -1 < 0$
   - $\Rightarrow \exists c \in (0,1)$ tal que $f(c) = 0$

## Aplicaciones Importantes
1. **Existencia de soluciones**: Garantiza raíces para ecuaciones no lineales
2. **Métodos numéricos**: Fundamenta el método de bisección
3. **Análisis matemático**: Herramienta básica en demostraciones de cálculo

## Observaciones Clave
1. **No constructivo**: Prueba existencia pero no proporciona el valor exacto
2. **Condición suficiente pero no necesaria**: Pueden existir raíces sin cambio de signo (ej: raíces dobles)
3. **Generalización**: Es la versión "raíz cero" del Teorema del Valor Intermedio

---
### Véase también
- [[Teorema del Valor Intermedio (TVI)]]
- [[Continuidad de Funciones]]

---
#### Vease también o relacionado
- [[Teorema del Valor Intermedio (TVI)]]
#### Referencias